### 谨慎使用的参数
Distributed Storage Network-DSN<br/>
https://subnomicon.subspace.network/docs/network/dsn/
<pre>
--out-peers
--in-peers
--dsn-target-connections
--dsn-pending-in-connections
--dsn-in-connections
</pre>

默认参数的设置考虑了普通消费者调制解调器/路由器的功能。调整某些参数可以通过增加并行性来增强 DSN 同步性能。但是，如果您决定大幅增加它们，请确保您的调制解调器/路由器的性能足以处理增加的流量。 节点：
<pre>
--dsn-out-connections
--dsn-pending-out-connections
</pre>