<h2><span>컨슈머 처리량을 제어해야 하는 이유</span></h2>
<h3><span>컨슈머 수평 확장의 한계</span></h3>
<p><span>일반적으로 Kafka Lag이 쌓이면 파티션과 컨슈머를 늘려 수평 확장한다. 컨슈머 수가 늘어나면 더 많은 메시지를 병렬로 처리할 수 있기 때문이다. </span><span>하지만 컨슈머가 DB나 외부 API에 의존하고 있다면 이야기가 달라진다. 컨슈머를 늘리는 것은 곧 외부 시스템으로 향하는 요청을 늘리는 것이기도 하다.</span></p>
<p><span>컨슈머가 토픽의 메시지를 읽어 DB에 INSERT하는 단순한 구조를 생각해 보자.</span></p>
<p><span>메시지 유입량이 급증하면 컨슈머 그룹의 처리량이 이를 따라가지 못해 Lag이 쌓인다. 이때 컨슈머를 무작정 늘리면 DB로 들어가는 쓰기 요청도 그만큼 증가한다.</span></p>
<p><span>DB의 CPU, 메모리, 커넥션 같은 리소스가 한계에 도달하면 컨슈머를 더 늘려도 처리량은 증가하지 않는다. 오히려 DB 전체의 응답이 느려져 같은 DB를 사용하는 다른 서비스에까지 영향을 줄 수 있다. </span><span>결국 컨슈머를 수평 확장하더라도 컨슈머 그룹의 최대 처리량은 의존하는 외부 시스템의 리소스 한계에 의해 결정된다.</span><span></span></p>
<h4><span>컨슈머 수로 처리량을 조절하기 어려운 이유</span></h4>
<p><span>그렇다면 DB가 감당할 수 있는 수준까지만 컨슈머 수를 맞추면 되지 않을까? </span><span>이 방법에는 몇 가지 한계가 있다.</span></p>
<ul>
<li><b><span>정량적으로 정하기 어렵다.</span></b><span> DB가 감당할 수 있는 컨슈머 수는 CPU, 메모리, 커넥션 등 여러 요소에 의해 결정된다. 같은 DB를 사용하는 다른 시스템의 부하에 따라서도 달라진다.</span></li>
<li><b><span>외부 시스템의 변화에 영향을 받는다.</span></b><span> 한 번 정한 컨슈머 수가 DB의 스펙이나 쿼리 패턴이 바뀌면 더 이상 적절하지 않을 수 있다.</span></li>
<li><b><span>리밸런싱이 발생한다.</span></b><span> 컨슈머 그룹의 구성원이 바뀌면 파티션 재할당을 위한 리밸런싱이 트리거된다. 리밸런싱 프로토콜에 따라 영향의 범위는 다르지만, 메시지 처리가 지연되고 커밋되지 않은 메시지가 다른 컨슈머에게 재할당되어 중복 처리될 수도 있다.</span></li>
</ul>
<p><span>이러한 이유로 컨슈머 수를 자주 변경하는 방식은 동적으로 처리량을 조절하기에 적합하지 않다. </span></p>
<p><span>대신 컨슈머 수는 충분히 확보해 두고, 컨슈머가 메시지를 처리하는 속도를 조절하는 방법을 생각해 볼 수 있다. </span><span>외부 시스템의 부하가 높아지면 메시지 처리를 잠시 멈추고, 부하가 낮아지면 다시 처리하는 방식이다. </span><span>이때 가장 먼저 떠오르는 방법은 </span><span>Thread.sleep()</span><span>이다. 하지만 Kafka Consumer는 </span><span>poll()</span><span> 호출 간격을 기준으로 컨슈머의 정상 동작 여부를 판단하기 때문에 단순히 스레드를 멈추는 방식에는 문제가 있다.</span></p>
<p><span>Kafka Consumer가 제공하는 </span><span>pause()</span><span>와 </span><span>resume()</span><span>을 사용하면 이 문제를 피하면서 메시지 수신을 제어할 수 있다.</span></p>
<h2>컨슈머 처리를 안전하게 지연시키는 방법</h2>
<h3><span>컨슈머의 생존 여부를 판단하는 기준</span></h3>
<p><span>쓰로틀링을 위해 컨슈머의 처리를 지연시키려면 어떤 지연이 컨슈머를 비정상으로 만들고, 어떤 지연은 괜찮은지 알아야 한다. </span><span>이를 위해 먼저 브로커의 Group Coordinator가 컨슈머 상태를 판단하는 방법을 살펴보자.</span></p>
<h4><span>Heartbeat</span></h4>
<p><span>컨슈머는 자신이 살아있음을 알리기 위해 주기적으로 Group Coordinator에 <b>heartbeat</b>를 보낸다. </span><span>이 heartbeat는 메시지를 처리하는 스레드가 아니라 별도의 백그라운드 스레드에서 전송된다. 따라서 메시지 처리가 오래 걸리더라도 컨슈머 프로세스가 살아있다면 heartbeat는 계속 전송된다. </span><span>컨슈머가 </span><span>session.timeout.ms</span><span> 동안 heartbeat를 보내지 않으면 Coordinator는 해당 컨슈머가 죽은 것으로 판단하고 그룹에서 제외한다. Kafka 3.0 이후 기본값은 45초다.</span></p>
<h4><span>poll() 호출 간격</span></h4>
<p><span>heartbeat가 정상이라는 것은 프로세스가 살아있다는 것만 보장한다. 메시지 처리가 무한 루프에 빠지거나 외부 시스템의 응답을 무한정 기다리고 있더라도 heartbeat는 계속 전송될 수 있기 때문이다.</span></p>
<p><span>그래서 Kafka는 한 가지를 더 확인한다. 바로 </span><b><span>poll()</span><span>이 </span><span>max.poll.interval.ms</span></b><span><b> 안에 다시 호출되는지</b>다. </span><span>컨슈머는 </span><span>poll()</span><span>을 호출해 최대 </span><span>max.poll.records</span><span>개(기본값 500)의 메시지를 가져오고, 이를 모두 처리한 뒤 다시 </span><span>poll()</span><span>을 호출한다.</span></p>
<p><span>이 호출 간격이 </span><span>max.poll.interval.ms</span><span>(기본값 5분)를 넘으면 컨슈머가 메시지 처리를 진행하지 못하고 있다고 판단하여 그룹에서 제외하고 리밸런싱을 트리거한다. </span></p>
<p><span>poll()</span><span>은 단순히 메시지를 가져오는 메서드가 아니다. 그룹 참여나 리밸런싱 같은 Group Coordinator와의 통신도 </span><span>poll()</span><span> 호출 과정에서 이루어진다. </span><span>즉, </span><span>poll()</span><span>은 컨슈머가 그룹의 정상적인 구성원으로 남아 있기 위해 주기적으로 호출해야 하는 메서드다.</span></p>
<hr contenteditable="false" />
<p><span>두 가지 판단 기준을 정리하면 다음과 같다. 두 조건 중 하나라도 만족하지 못하면 해당 컨슈머는 그룹에서 제외될 수 있다.</span></p>
<table border="1" style="border-collapse: collapse; width: 100%;">
<tbody>
<tr>
<td><span>판단 요소</span></td>
<td><span>담당 스레드</span></td>
<td><span>확인하는 것</span></td>
<td><span>기준 초과 시</span></td>
</tr>
<tr>
<td><span>heartbeat</span></td>
<td><span>백그라운드 스레드</span></td>
<td><span>컨슈머 프로세스가 살아있는가</span></td>
<td><span>session.timeout.ms</span><span> 초과 시 그룹에서 제외</span></td>
</tr>
<tr>
<td><span>poll()</span><span> 호출 간격</span></td>
<td><span>컨슈머 스레드</span></td>
<td><span>컨슈머가 메시지 처리를 진행하고 있는가</span></td>
<td><span>max.poll.interval.ms</span><span> 초과 시 그룹에서 제외</span></td>
</tr>
</tbody>
</table>
<h3><span>Thread.sleep()으로 지연시킬 때의 문제</span></h3>
<h4><span>1. sleep 중에는 poll()이 호출되지 않는다</span></h4>
<p><span>컨슈머를 지연시키는 가장 간단한 방법은 리스너 메서드의 마지막에 </span><span>Thread.sleep()</span><span>을 호출하는 것이다. </span><span>컨슈머 스레드가 멈춰 있는 동안에는 해당 컨슈머가 담당하는 파티션의 메시지를 처리하지 않으므로 의도한 대로 쓰로틀링이 적용된다. </span><span>Thread.sleep()</span><span>을 호출해도 heartbeat는 별도의 스레드에서 계속 전송되기 때문에 </span><span>session.timeout.ms</span><span>와는 무관하다. </span><span>문제는 컨슈머 스레드가 sleep하는 동안 </span><span>poll()</span><span>이 호출되지 않는다는 점이다.</span></p>
<p><span>리스너 종류에 따라 </span><span>max.poll.interval.ms</span><span>와 비교해야 하는 시간은 다음과 같다.</span></p>
<table border="1" style="border-collapse: collapse; width: 100%;">
<tbody>
<tr>
<td>리스너 종류</td>
<td>만족해야 하는 조건</td>
</tr>
<tr>
<td><span>Record 리스너</span></td>
<td><span>max.poll.interval.ms</span><span> &gt; (메시지당 처리 시간 + sleep 시간) &times; 메시지 수</span></td>
</tr>
<tr>
<td><span>Batch 리스너</span></td>
<td><span>max.poll.interval.ms</span><span> &gt; 전체 메시지 처리 시간 + sleep 시간</span></td>
</tr>
</tbody>
</table>
<p><span>Record 리스너는 </span><span>poll()</span><span>로 가져온 메시지를 하나씩 처리하기 때문에 메시지마다 sleep이 누적된다. </span><span>Batch 리스너는 한 번의 </span><span>poll()</span><span>로 가져온 메시지를 일괄 처리하므로 메시지마다 sleep이 누적되지는 않는다. 다만 전체 메시지 처리 시간에 sleep 시간이 더해진다는 점은 동일하다.</span></p>
<h4><span>2. 쓰로틀링의 목적과 충돌한다</span></h4>
<p><span>동적 쓰로틀링은 외부 시스템의 부하가 높을수록 지연 시간을 늘린다. 그런데 지연 시간이 늘어날수록 </span><span>max.poll.interval.ms</span><span>를 넘길 가능성도 커진다. </span><span>쓰로틀링이 가장 필요한 순간에 오히려 리밸런싱 위험도 가장 높아지는 것이다. </span><span>이를 피하려면 </span><span>max.poll.interval.ms</span><span>를 충분히 늘려 두고, 메시지당 처리 시간과 지연 시간의 상한, </span><span>max.poll.records</span><span>를 함께 고려해야 한다. 하지만 메시지당 처리 시간을 정확하게 알기도 어렵고 설정값을 바꿀 때마다 전체 시간을 다시 계산해야 한다. </span><span>참고로 Spring Kafka도 </span><span>idleBetweenPolls</span><span>라는 컨테이너 속성으로 poll 사이에 sleep을 적용할 수 있다. 다만 처리 시간과 이 값의 합이 </span><span>max.poll.interval.ms</span><span>보다 작아야 한다는 제약은 동일하다.</span></p>
<h3 style="color: #000000; text-align: start;"><span>pause()와 resume()</span></h3>
<p><span>KafkaConsumer는 파티션 단위로 메시지 수신을 일시 중단하고 재개하는 API를 제공한다.</span></p>
<pre class="java"><code>void pause(Collection&lt;TopicPartition&gt; partitions);

void resume(Collection&lt;TopicPartition&gt; partitions);

Set&lt;TopicPartition&gt; paused();</code></pre>
<h4><span><span>동작 방식</span></span></h4>
<p><span>pause()</span><span>를 호출하면 해당 파티션에 대한 새로운 Fetch가 중단되고, </span><span>resume()</span><span>을 호출하기 전까지 </span><span>poll()</span><span>에서도 해당 파티션의 레코드를 반환하지 않는다. </span><span>핵심은 </span><span>pause()</span><span>가 파티션 구독을 해제하는 것이 아니라 메시지를 가져오는 것만 멈춘다는 점이다. </span><span>pause()</span><span>는 </span><span>poll()</span><span>의 호출을 멈추는 것이 아니다. pause된 컨슈머도 </span><span>poll()</span><span>을 계속 호출하며, 다만 pause된 파티션에서는 레코드를 가져오지 않는다.</span></p>
<p><figure class="imageblock widthContent"><span><img height="746" src="https://blog.kakaocdn.net/dn/bZ7Mqi/dJMcaiMEEWw/XWrkoa1r2Nk8Tb81qsHxO0/img.png" width="1794" /></span></figure>
</p>
<p><span>즉, <b><span>메시지 수신만 중단할 뿐, 파티션 할당 상태는 유지한다는 것</span></b><span>이다. 이처럼&nbsp;</span>pause된 컨슈머도 </span><span>poll()</span><span>을 호출하고 있으므로 </span><span>max.poll.interval.ms</span><span>의 타이머는 계속 초기화되고, Group Coordinator와의 통신도 유지된다. </span><span>따라서 정상적으로 </span><span>poll()</span><span>을 계속 호출하는 한 pause 상태 자체가 </span><span>max.poll.interval.ms</span><span> 초과를 유발하지는 않는다.</span></p>
<p><span><span>Thread.sleep()</span><span>과 비교하면 그 차이가 명확하다.</span></span></p>
<table border="1" style="border-collapse: collapse; width: 100%;">
<tbody>
<tr>
<td style="width: 33.3333%;">구분</td>
<td style="width: 33.3333%;">Thread.sleep()</td>
<td style="width: 33.3333%;">pause() / resume()</td>
</tr>
<tr>
<td style="width: 33.3333%;">컨슈머 스레드</td>
<td style="width: 33.3333%;">멈춤</td>
<td style="width: 33.3333%;">계속 동작</td>
</tr>
<tr>
<td style="width: 33.3333%;">poll() 호출</td>
<td style="width: 33.3333%;">중단됨</td>
<td style="width: 33.3333%;">계속 호출됨</td>
</tr>
<tr>
<td style="width: 33.3333%;">heartbeat</td>
<td style="width: 33.3333%;">유지됨</td>
<td style="width: 33.3333%;">유지됨</td>
</tr>
<tr>
<td style="width: 33.3333%;">메시지 fetch</td>
<td style="width: 33.3333%;">이미 가져온 메시지 처리만 지연</td>
<td style="width: 33.3333%;">새로운 fetch 중단</td>
</tr>
<tr>
<td style="width: 33.3333%;">리밸런싱 위험</td>
<td style="width: 33.3333%;">max.poll.interval.ms 초과 시 발생</td>
<td style="width: 33.3333%;">pause 자체로 인한 초과 위험 없음</td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>
<p><span>컨슈머는 성능을 위해 </span><span>poll()</span><span>이 메시지를 반환하기 전에 다음 fetch 요청을 미리 보내고, 응답을 로컬 버퍼(</span><span>completedFetches</span><span>)에 쌓아 둔다. </span><span>그렇다면 </span><span>pause()</span><span>를 호출했을 때 이미 버퍼에 들어 있던 데이터는 어떻게 될까?</span></p>
<p><span>Kafka 2.4.0 이전에는 pause된 파티션의 버퍼를 버렸고, </span><span>resume()</span><span> 이후 같은 데이터를 브로커에서 다시 fetch해야 했다. 짧은 주기로 pause와 resume을 반복하게 되면 같은 데이터를 계속 네트워크로 전송받는 낭비가 생기는 것이다. </span><span>이를 개선하기 위해 Kafka 2.4.0부터는 <b>파티션이 resume()될 때까지 기존 버퍼를 버리지 않고 데이터를 유지</b>하도록&nbsp;변경되었다.</span></p>
<p><span>이처럼 pause()는 컨슈머의 그룹 참여 상태를 유지하면서 메세지 수신만 제어할 수 있기 때문에 동적 쓰로틀링에 적합하다.&nbsp;</span></p>
<h4>Spring Kafka의 pause()</h4>
<p><span>Spring Kafka에서는 KafkaConsumer를 직접 다루는 대신 </span><span>MessageListenerContainer</span><span>의 </span><span>pause()</span><span>와 </span><span>resume()</span><span>을 사용한다.</span></p>
<p>KafkaConsumer는 thread-safe하지 않아 컨슈머 스레드 외부에서 직접 제어할 수 없다. 따라서 pause()를 호출하면 컨테이너가 요청만 기록하고, 실제 pause는 컨슈머 스레드가 다음 poll 루프에서 적용한다. 즉 pause는 호출 즉시 반영되지 않는 비동기 동작이며, 요청 시점과 실제 상태 사이에 차이가 생긴다. 때문에 두 상태를 구분해서 확인해야 한다.</p>
<pre class="java" id="code_1797763503360"><code>container.pause();

container.isPauseRequested(); // pause 요청 여부
container.isConsumerPaused(); // 실제 pause 상태</code></pre>
<p>실제로 pause/resume이 적용되는 시점에는 ConsumerPausedEvent, ConsumerResumedEvent가 발행되므로, 정확한 전환 시점은 이 이벤트로 확인할 수 있다. 한편 pause 상태에서도 컨테이너는 그룹 소속을 유지하기 위해 poll()을 계속 호출하며, 이때 대기 시간으로 pollTimeoutWhilePaused(기본 100ms)가 사용된다.</p>
<h4>Spring Kakfa의 resume()</h4>
<p><span>pause()</span><span>로 메시지 수신을 중단했다면 일정 시간이 지난 뒤 </span><span>resume()</span><span>을 호출해야 한다. </span></p>
<p><span>Spring Kafka가 제공하는 ListenerContainerPauseService를 사용하면 "일정 시간 동안 pause했다가 자동으로 resume"하는 과정을 직접 구현하지 않아도 된다. pause 요청, 상태 확인, resume 예약을 서비스가 대신 처리해 준다.</span></p>
<pre class="java" id="code_1797763983841"><code>// 코드
public void pause(MessageListenerContainer container, Duration delay) {
    container.pause();

    scheduler.schedule(
        container::resume,
        Instant.now().plus(delay)
    );
}

// 호출 부 (30초 동안 pause한 뒤 자동으로 resume)
pauseService.pause("myListenerId", Duration.ofSeconds(30));</code></pre>
<p>사용할 때 주의할 점이 두 가지 있다.</p>
<p><b>1. 같은 컨테이너에 pause 요청을 반복해서 보내지 않는다.</b><br />pause는 비동기로 동작하기 때문에 요청 직후에는 아직 실제로 pause되지 않은 상태다. 이 시점에 부하 감지 로직이 pause를 다시 호출하면 resume 작업이 중복으로 예약되어, 의도한 시점과 다르게 resume될 수 있다. 따라서 이미 pause를 요청했다면 isPauseRequested() 등으로 pause 요청 여부를 확인하여 다시 요청하지 않아야 한다.</p>
<p><b>2. pause가 반영되는 시점은 pauseImmediate로 선택할 수 있다.</b><br />Spring Kafka 2.9부터는 이 옵션을 설정할 수 있다.</p>
<table border="1" style="border-collapse: collapse; width: 100%;">
<tbody>
<tr>
<td style="width: 18.3721%;">설정</td>
<td style="width: 81.6279%;">동작</td>
</tr>
<tr>
<td style="width: 18.3721%;">false (기본값)</td>
<td style="width: 81.6279%;">현재 poll로 가져온 레코드를 모두 처리한 뒤 pause 반영</td>
</tr>
<tr>
<td style="width: 18.3721%;">true</td>
<td style="width: 81.6279%;">현재 처리 중인 레코드까지만 처리하고 바로 pause 반영</td>
</tr>
</tbody>
</table>
<h4><span>한 판 정리</span></h4>
<p><figure class="imageblock widthContent"><span><img height="568" src="https://blog.kakaocdn.net/dn/lNz0S/dJMcaaONxFo/GcA62nRbUKNKgQMW9Dj2HK/img.png" width="937" /></span></figure>
</p>
<h3>동적 Throttling 구현</h3>
<p>이제 외부 시스템의 부하에 따라 컨슈머의 처리량을 조절해보자. 앞서 살펴본 pause()와 resume()을 이용하면 컨슈머의 소비 속도를 동적으로 제어할 수 있다.&nbsp;</p>
<h4>Throttling 제어</h4>
<p>먼저 컨슈머의 일시 정지와 재개를 담당하는 클래스를 구현한다.</p>
<pre class="java" id="code_1797764818709"><code>@Component
@RequiredArgsConstructor
public class ConsumerThrottle {

    private final KafkaListenerEndpointRegistry registry;
    private final TaskScheduler taskScheduler;

    private final AtomicBoolean paused = new AtomicBoolean(false);

    public void pause(String listenerId, Duration delay) {
        if (delay == null || delay.isZero() || delay.isNegative()) {
            return;
        }

        // 이미 pause 상태라면 중복 요청하지 않는다.
        if (!paused.compareAndSet(false, true)) {
            return;
        }

        MessageListenerContainer container =
                registry.getListenerContainer(listenerId);

        if (container == null) {
            paused.set(false);
            throw new IllegalArgumentException(
                    "Listener container not found: " + listenerId
            );
        }

        container.pause();

        taskScheduler.schedule(() -&gt; {
            try {
                container.resume();
            } finally {
                paused.set(false);
            }
        }, Instant.now().plus(delay));
    }
}</code></pre>
<p><span>pause()를 호출하여</span><span>&nbsp;</span><span>컨테이너에 일시 정지를 요청하면 Spring Kafka가 실제 컨슈머 스레드에서 해당 요청을 반영한다. Resume은</span><span>&nbsp;</span><span>TaskScheduler</span><span>에 예약한다. 지정한 시간이 지나면 </span><span>resume()</span><span>을 호출하고, 컨슈머는 다시 메시지를 가져오기 시작한다.</span></p>
<p>이때, AtomicBoolean으로 선언한 paused 플래그를 사용하면 중복된 pause 요청이 들어와도 resume 작업이 여러 번 예약되는 것을 막을 수 있다. 이미 정지 상태일 때 들어온 추가 요청은 무시하므로, 최초 요청 시 설정된 대기 시간이 그대로 유지된다.</p>
<h4><span>리스너 적용</span></h4>
<p><span>이제 메시지를 처리하는 리스너에서 과부하 상황을 감지하고 쓰로틀링을 요청하면 된다.</span></p>
<pre class="java" id="code_1797764876381"><code>@Component
@RequiredArgsConstructor
public class OrderListener {

    private static final String LISTENER_ID = "order-listener";

    private final ExternalApiClient externalApiClient;
    private final ConsumerThrottle consumerThrottle;

    @KafkaListener(
        id = LISTENER_ID,
        topics = "orders",
        containerFactory = "batchKafkaListenerContainerFactory"
    )
    public void listen(List&lt;OrderEvent&gt; events) {
        for (OrderEvent event : events) {
            ApiResponse response = externalApiClient.send(event);

            if (response.isOverloaded()) {
                Duration retryAfter = response.getRetryAfter();

                consumerThrottle.pause(LISTENER_ID, retryAfter);
            }
        }
    }
}</code></pre>
<p><span>외부 API가 과부하 응답을 반환하면 컨슈머에 pause를 요청한다. 이후 예약된 시간이 지나면 자동으로 resume된다.</span></p>
<p><span>이때 pause()는 즉시 현재 배치 처리를 중단하는 것이 아니라 다음 poll부터 적용된다. 따라서 기본 설정에서는 현재 전달받은 배치의 나머지 레코드도 계속 처리한다. </span><span>현재 처리 중인 레코드까지만 처리하고 나머지를 보류하고 싶다면 Spring Kafka 2.9부터 제공하는 pauseImmediate 옵션을 사용할 수 있다.</span></p>
<pre class="java" id="code_1797764971816"><code>factory.getContainerProperties().setPauseImmediate(true);</code></pre>
<p>이 옵션을 사용하면 현재 처리 중인 레코드 이후의 나머지 레코드는 컨테이너 내부에 보관되며, resume 이후 다시 전달된다.</p>
<h2>참고 자료</h2>
<p><a href="https://techblog.woowahan.com/20156/">https://techblog.woowahan.com/20156/</a></p>
<figure contenteditable="false" id="og_1792675534566"><a href="https://techblog.woowahan.com/20156/" rel="noopener" target="_blank">
<div class="og-image">&nbsp;</div>
<div class="og-text">
<p class="og-title">카프카 컨슈머에 동적 쓰로틀링 적용하기 | 우아한형제들 기술블로그</p>
<p class="og-desc">이 글은 카프카(Kafka)를 사용하는 스프링 환경에서 메시지 처리 속도를 동적으로 조절해야하는 상황과 여러 쓰로틀링 기법들을 소개합니다. 카프카를 사용하는 스프링 프레임워크 환경에 익숙</p>
<p class="og-host">techblog.woowahan.com</p>
</div>
</a></figure>
<p>&nbsp;</p>