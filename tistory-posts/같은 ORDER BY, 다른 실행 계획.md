<h2>JOIN 하나 추가했을 뿐인데 Filesort가 발생했다.</h2>
<p>MySQL에서 ORDER BY를 사용할 때 정렬 컬럼에 적절한 인덱스가 존재한다면 별도의 정렬 작업 없이 데이터를 조회할 수 있다. 그렇다면 ORDER BY 조건이 동일하고, 정렬 컬럼에 대한 인덱스도 동일한데 JOIN을 추가하면 어떻게 될까? 다음 두 쿼리를 살펴보자.</p>
<pre class="n1ql"><code>SELECT
    E.employee_id,
    E.department_id,
    E.hire_date
FROM employee E
WHERE E.status = 'ACTIVE'
ORDER BY E.hire_date ASC, E.employee_id ASC
LIMIT 1000;</code></pre>
<p>먼저 employee 테이블에서 특정 조건에 해당하는 데이터를 조회하고, 입사일 순서대로 정렬하는 쿼리다. 이 쿼리는 적절한 인덱스를 활용하여 별도의 Filesort 없이 정렬을 처리할 수 있다. 그런데 여기에 department 테이블을 JOIN하는 조건을 추가해 보자.</p>
<pre class="n1ql"><code>SELECT
    E.employee_id,
    E.department_id,
    E.hire_date,
    D.department_name
FROM employee E
JOIN department D
    ON D.department_id = E.department_id
WHERE E.status = 'ACTIVE'
ORDER BY E.hire_date ASC, E.employee_id ASC
LIMIT 1000;</code></pre>
<p>ORDER BY 조건은 그대로이고, 정렬에 사용되는 컬럼도 변경되지 않았다. 그런데 실행 계획을 확인해 보면 JOIN 추가 전후로 서로 다른 실행 계획이 선택될 수 있으며, 기존에는 발생하지 않던 Filesort가 발생할 수도 있다.</p>
<p>왜 이런 현상이 발생하는 걸까? 단순히 JOIN 하나가 추가되었을 뿐인데 인덱스를 통한 정렬이 불가능해지는 이유는 무엇일까?</p>
<p>이를 이해하기 위해 MySQL의 인덱스 정렬 특성부터 JOIN의 동작 원리, 그리고 옵티마이저가 실행 계획을 선택하는 과정까지 살펴보자.</p>
<h2>MySQL의 인덱스와 정렬</h2>
<h3>B+Tree 인덱스의 정렬 특성</h3>
<p>먼저 MySQL에서 인덱스를 통해 정렬을 처리할 수 있는 이유부터 살펴보자. InnoDB는 인덱스를 B+Tree 자료구조로 관리한다.</p>
<p>B+Tree는 데이터를 탐색하기 위한 트리 구조이면서, 리프 노드에 저장된 키들이 정렬된 상태를 유지한다는 특징이 있다. 특히 리프 노드들은 서로 연결되어 있기 때문에 특정 위치에서 시작하여 이후의 데이터를 순차적으로 탐색할 수 있다.</p>
<p>예를 들어 다음과 같은 인덱스가 있다고 가정해 보자.</p>
<pre class="n1ql"><code>CREATE INDEX idx_hire_date ON employee (hire_date);</code></pre>
<p>이 인덱스는 hire_date을 기준으로 정렬된 상태로 관리된다.</p>
<pre class="n1ql"><code>SELECT *
FROM employee
ORDER BY hire_at ASC;</code></pre>
<p>따라서 위와 같은 쿼리를 실행한다면 별도의 정렬 작업 없이 인덱스의 리프 노드를 순차적으로 읽어 결과를 반환할 수 있다. 인덱스가 이미 원하는 정렬 순서를 유지하고 있기 때문이다.</p>
<p>반대로 인덱스를 사용하지 못하거나 인덱스가 원하는 정렬 순서를 제공하지 못한다면 어떻게 될까? 이때 MySQL은 별도의 정렬 작업을 수행해야 한다. 이것이 바로 Filesort다.</p>
<h4>Filesort</h4>
<p>filesort는 MySQL이 인덱스를 통해 ORDER BY 조건을 만족할 수 없을 때 사용하는 정렬 알고리즘이다.</p>
<p>이름에 File이 들어가 있기 때문에 무조건 디스크에 파일을 생성하여 정렬한다고 생각할 수 있지만, 반드시 그런 것은 아니다. 정렬할 데이터가 메모리에서 처리 가능한 크기라면 메모리에서 정렬을 수행할 수 있다. 반면 정렬에 필요한 메모리가 부족하다면 임시 파일을 사용하는 외부 정렬이 발생할 수 있다.</p>
<p>MySQL의 Filesort는 정렬 키와 함께, 조회할 컬럼 값 또는 해당 행을 다시 찾기 위한 정보를 모아 정렬한 뒤 결과를 반환한다. 인덱스의 정렬 순서를 그대로 이용할 때와 달리 별도의 정렬 단계가 필요한 것이다.</p>
<p>다만 성능을 따질 때는 Filesort의 발생 여부보다 정렬해야 하는 데이터의 양이 더 중요하다. MySQL은 정렬을 위해 소트 버퍼(sort buffer)라는 별도의 메모리 공간을 할당받아 사용하는데, 정렬할 데이터가 소트 버퍼보다 크면 디스크를 임시 저장 공간으로 사용한다.</p>
<p>먼저 소트 버퍼에 담을 수 있는 만큼의 레코드를 가져와 정렬한 뒤 그 결과를 디스크에 기록하고, 남은 레코드에 대해서도 이 과정을 반복한다. 그런 다음 디스크에 저장된 정렬 결과들을 병합해 전체 순서를 맞추는데, 병합할 조각이 많아 여러 차례에 걸쳐 합치는 것을 멀티 머지(Multi-merge)라고 한다. 이 과정은 디스크 읽기와 쓰기를 유발하며, 정렬할 데이터가 많을수록 조각이 늘어나 병합 부담도 커진다.</p>
<p>따라서 정렬 대상이 많다면 인덱스를 활용해 별도의 정렬 단계를 없애는 방안을 검토하는 것이 좋다.</p>
<h4>복합 인덱스와 ORDER BY</h4>
<p>복합 인덱스에서도 동일하게 정렬을 활용할 수 있을까? 다음과 같은 인덱스를 생각해 보자.</p>
<pre class="sql"><code>CREATE INDEX idx_status_hire_date ON employee(status, hire_date);</code></pre>
<p>복합 인덱스는 인덱스에 정의된 컬럼 순서대로 정렬된다. 위 인덱스는 먼저 status를 기준으로 정렬하고, 동일한 status 안에서는 hire_date을 기준으로 정렬한다. 따라서 다음 쿼리는 인덱스를 통해 정렬을 처리할 수 있다.</p>
<pre class="sql"><code>SELECT *
FROM employee
WHERE status = 'ACTIVE'
ORDER BY hire_date ASC;</code></pre>
<p>status가 동등 조건으로 고정되어 있기 때문에, 해당 조건에 해당하는 인덱스 범위 안에서는 hire_date 순서가 유지된다. 이처럼 복합 인덱스를 사용할 때는 WHERE 조건과 ORDER BY 조건을 함께 고려해야 한다.</p>
<p>여기서 한 가지 더 살펴볼 부분이 있다. InnoDB의 세컨더리 인덱스는 리프 노드에 프라이머리 키 값을 함께 저장한다. 때문에 세컨더리 인덱스의 리프 노드에는 논리적으로 <code>(status, expire_at, auth_token_id)</code>과 같은 키가 저장된다.</p>
<p><span>따라서 </span><span>status</span><span>가 동등 조건으로 고정되어 있다면, </span><span>expire_at</span><span>뿐만 아니라 동일한 </span><span>expire_at</span><span> 내에서 프라이머리 키 순서도 활용할 수 있다. </span></p>
<p><span>즉, 다음과 같은 정렬도 인덱스만으로 처리할 수 있는 것이다.</span></p>
<pre class="sql"><code>SELECT *
FROM employee
WHERE status = 'OK'
ORDER BY hire_at ASC, employee_id ASC;</code></pre>
<p>물론 이는 employee_id가 프라이머리 키이고, 인덱스에서 hire_at 뒤에 다른 컬럼이 없다는 전제에서 성립한다.</p>
<hr contenteditable="false" />
<p>정리하면, <b>인덱스를 이용한 정렬</b>을 위해서는 반드시 <b>ORDER BY에 명시된 칼럼이 제일 먼저 읽는 테이블</b>에 속하고, ORDER BY의 <b>순서대로 생성된 인덱스</b>가 있어야 한다. 또한, WHERE절에 첫번째로 읽는 테이블의 칼럼에 대한 조건이 있다면 그 조건과 ORDER BY는 같은 인덱스를 사용할 수 있어야 한다.</p>
<h3>Join의 동작 원리</h3>
<p><span>인덱스를 통해 정렬을 처리할 수 있다는 사실은 이해했다. </span><span>그렇다면 왜 JOIN이 추가되면서 기존의 인덱스 정렬이 깨지는 걸까?</span></p>
<p><span>이를 이해하려면 MySQL이 JOIN을 어떤 방식으로 수행하는지 알아야 한다.</span></p>
<h4><span>Nested Loop Join</span></h4>
<p><span style="background-color: #ffffff; color: #353638; text-align: left;">MySQL<span>은 JOIN을 수행할 때</span> 기본적으로 Nested Loop Join을 사용하여 테이블을 조인한다.<span style="color: #666666;">(다른 결합 알고리즘에 대해 알고 싶다면</span> <a href="https://wing1008.tistory.com/47" rel="noopener" target="_blank">해당글</a><span style="color: #666666;">을 참고하자) </span></span><span>Nested Loop Join은 말 그대로 중첩된 반복문을 통해 두 테이블의 데이터를 조합하는 방식이다. </span></p>
<p><span>예를 들어 다음과 같은 쿼리가 있다고 가정해 보자.</span></p>
<pre class="sql"><code>SELECT *
FROM member M
JOIN orders O
    ON O.member_id = M.member_id;</code></pre>
<p><span>Nested Loop Join은 개념적으로 다음과 같이 동작한다.</span></p>
<pre class="java"><code>for (Member member : members) {
    for (Order order : orders) {
        if (member.getMemberId() == order.getMemberId()) {
            // 결과 반환
        }
    }
}</code></pre>
<p style="color: #333333; text-align: start;">실제 MySQL은 안쪽 루프에서 테이블 전체를 매번 탐색하지 않도록 주로 인덱스를 활용한다. 이렇게 탐색 방식은 최적화되지만, 먼저 읽어오는 테이블의 레코드를 기준으로 다음 테이블의 데이터를 조회하고, 이를 반복하면서 결과를 만들어낸다는 기본 원리는 같다.</p>
<p>이때 <b>바깥쪽에서 먼저 읽는 테이블을 드라이빙 테이블, 안쪽에서 조회되는 테이블을 드리븐 테이블</b>이라고 한다.</p>
<h4><span>Driving Table과 Driven Table</span></h4>
<p><span>Nested Loop Join에서 먼저 읽어오는 테이블을 Driving Table, 이후 조회되는 테이블을 Driven Table이라고 부른다.</span></p>
<pre class="sql"><code>SELECT *
FROM member M
JOIN orders O
    ON O.member_id = M.member_id;</code></pre>
<p><span>이때, 실행 계획이 다음과 같다면, member가 Driving Table이고 orders가 Driven Table이다.</span></p>
<pre class="sql"><code>+----+-------------+-------+------------+------+----------------------+----------------------+---------+------------------+------+----------+-------+
| id | select_type | table | partitions | type | possible_keys        | key                  | key_len | ref              | rows | filtered | Extra |
+----+-------------+-------+------------+------+----------------------+----------------------+---------+------------------+------+----------+-------+
|  1 | SIMPLE      | M     | NULL       | ALL  | PRIMARY              | NULL                 | NULL    | NULL             | 1000 |   100.00 | NULL  |
|  1 | SIMPLE      | O     | NULL       | ref  | idx_orders_member_id | idx_orders_member_id | 8       | shop.M.member_id |   10 |   100.00 | NULL  |
+----+-------------+-------+------------+------+----------------------+----------------------+---------+------------------+------+----------+-------+</code></pre>
<p>실행계획에서 가장 먼저 볼 것은 id와 행의 순서다. 위처럼 단순 조인에서 id가 같으면 일반적으로 위에 출력된 테이블부터 읽는다. 따라서 첫 번째 행의 M이 드라이빙 테이블, 그다음 행의 O가 드리븐 테이블이다.</p>
<p>ref 컬럼을 보면 이 관계를 확인할 수 있다. O 행의 ref가 shop.M.member_id인데, 이는 M에서 읽은 member_id 값으로 O의 인덱스를 탐색한다는 뜻이다.</p>
<hr contenteditable="false" />
<p><span><b>SQL에 작성된 테이블의 순서와 실제 실행 순서가 반드시 동일한 것은 아니다. </b></span><span>MySQL 옵티마이저는 여러 테이블의 조인 순서를 고려하여 더 효율적이라고 판단되는 실행 계획을 선택한다. </span><span>그렇다면 Driving Table이 변경되면 어떤 차이가 발생할까?</span></p>
<h3><span>Driving Table이 결과의 정렬 순서에 미치는 영향</span></h3>
<p><span>Nested Loop Join의 동작을 조금 더 자세히 살펴보자. </span><span>다음과 같은 데이터가 있다고 가정하자.</span></p>
<p><figure class="imageblock widthContent"><span><img height="758" src="https://blog.kakaocdn.net/dn/bq2vkQ/dJMcag9cvmz/KeoeBnSSXfid8C1Y2Tuwi0/img.png" width="1706" /></span></figure>
</p>
<p>&nbsp;</p>
<p><span>먼저 </span><span>member</span><span>를 Driving Table로 사용하는 경우를 생각해 보자. </span><span>Driving Table인 </span><span>member</span><span>에서 읽어온 순서대로 Driven Table의 데이터를 탐색한다. 즉, member 테이블에 존재하는 데이터 3개를 우선 읽고 각 member_id로 orders 테이블을 탐색한다.</span></p>
<p><span><span>반대로 </span><span>orders</span><span>가 Driving Table이라면 반대로 동작한다. orders 테이블의 데이터를 우선 읽은 후, order 테이블에 존재하는 데이터의 member_id로 member 테이블을 탐색한다.</span></span></p>
<p><figure class="imageblock widthContent"><span><img height="1038" src="https://blog.kakaocdn.net/dn/Gctem/dJMcafifMOx/eytFh4LuNBOjFJUuALAcj0/img.png" width="1690" /></span><figcaption>요약 사진</figcaption>
</figure>
</p>
<p>이러한 특성 때문에 드라이빙 테이블을 읽는 순서는 조인 결과의 순서에도 영향을 줄 수 있다.</p>
<p><b>ORDER BY의 컬럼이 드라이빙 테이블에 있고 Nested Loop Join이 그 테이블을 원하는 인덱스 순서대로 처리한다면, 별도의 정렬 없이 결과를 만들 수 있다.</b> 반면 드리븐 테이블의 컬럼을 기준으로 정렬하거나 조인 과정에서 순서가 유지되지 않으면, 일반적으로 filesort 같은 별도의 정렬 작업이 필요하다.</p>
<h4><span>번외) Cost-Based Optimizer</span></h4>
<p><span>MySQL 옵티마이저는 여러 실행 계획 중 예상 비용이 가장 낮은 실행 계획을 선택하려고 한다. </span><span>이때 단순히 인덱스를 사용하는지 여부만 고려하는 것이 아니다. </span><span>다음과 같은 요소들을 종합적으로 고려한다.</span></p>
<ul>
<li><span>테이블의 전체 레코드 수</span></li>
<li><span>WHERE 조건을 만족하는 예상 레코드 수</span></li>
<li><span>인덱스의 카디널리티(Cardinality)</span></li>
<li><span>인덱스를 통해 접근하는 비용</span></li>
<li><span>JOIN 과정에서 발생하는 레코드 탐색 비용</span></li>
<li><span>정렬 및 임시 테이블 생성 비용</span></li>
</ul>
<p><span>예를 들어 다음과 같은 두 개의 테이블이 있다고 가정하자.</span></p>
<blockquote>organization<br />전체 레코드: 10,000건특정 org_code 조건에 해당하는 레코드: 10건<br /><br />employee<br />전체 레코드: 1,000만 건status = 'OK' 조건에 해당하는 레코드: 500만 건</blockquote>
<p>&nbsp;</p>
<p><span>그리고 <span>두 테이블을 JOIN하는 쿼리가 있다고 가정해 보자.</span></span></p>
<pre class="sql"><code>SELECT *
FROM employee E
JOIN organization O
    ON O.organization_id = E.organization_id
WHERE
    E.status = 'OK'
    AND O.org_code = 'KakaoPay';</code></pre>
<p><span>MySQL 입장에서는 두 가지 실행 계획을 고려할 수 있다.</span></p>
<p>&nbsp;</p>
<p><b><span>1. employee을 Driving Table로 사용하는 경우</span></b></p>
<p><span>employee 테이블에서 status가 OK인 데이터들을 우선 읽은 후 각 데이터의 organization_id로 organization 테이블을 조회하여 org_code 조건에 맞는 데이터들을 확인한다. employee 테이블<span>에서 500만 건을 읽어야 한다면 이후 organization을 조회하는 작업도 상당히 많이 발생할 수 있다.</span></span></p>
<p>&nbsp;</p>
<p><b><span>2. organization을 Driving Table로 사용하는 경우</span></b></p>
<p><span>반면 organization 테이블을 먼저 읽게 될 경우, org_code 조건을 충족하는 데이터 10건만 조회 후, 해당 조직에 속한 사원 테이블의 데이터만 찾아보는 방식으로 동작한다. 이는 1번의 실행계획을 선택하는 것보다 더 효율적인 방법이 될 수도 있기 때문에&nbsp;</span><span>옵티마이저는 organization을 먼저 읽는 실행 계획을 선택할 수 있다.</span></p>
<p>&nbsp;</p>
<p><span>즉,</span><span>&nbsp;</span><span>MySQL 옵티마이저는 Filesort를 제거하는 것만을 목표로 하지 않는다는 점</span><span>이다. </span><span><b>전체 쿼리의 실행 비용을 최소화하는 것이 목적</b>이기 때문에 정렬 작업이 발생하더라도 JOIN 과정에서 읽어야 하는 레코드 수가 줄어드는 실행 계획을 선택할 수 있다. 따라서</span><span>&nbsp;Filesort가 발생했다고 해서 반드시 옵티마이저가 잘못된 실행 계획을 선택했다고 볼 수는 없다.</span></p>