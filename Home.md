Welcome to the mps wiki!
   
   该项目是做大数据的过滤和去重以及发送，在项目实现的过程中，遇到的问题是过滤去重的效率慢。后经过各位大大的方案支持，讨论出，对于大数据的过滤去重，效率最高的方案是使用bitset.# 

   在此之前，使用的过滤去重方案是使用redis的sdiff操作，直接比较两个队列的不同值，然后存放到另外一个队列中，从而达到过滤去重的效果，进过测试，发现两个队列的sdiff操作，队列的数据量为1000w，耗时为7000ms。假如有500个队列比较的时候，效率可想而知，是低的可怜，不能满足业务需求。# 

  使用bitset的方案如下：
  1、将token <-> id,将映射关系放到redis中

  2、将队列中的数据根据redis中的映射关系，返回来的id,生成bitset放到redis中（redis.set("task".getBytes(),bitset.asByteArray())）

  3、过滤时，将任务的bitset的从redis中取出来，进行bitsetA.and(bitsetB) ,bitsetB.xor(bitsetA)，可以实现taskB去重过滤掉taskA中的数据

  4、将过滤完后的任务bitSet转换成需要发送的数据，放到队列中。（bitset的下标就是映射的id,从redis的映射关系中取回token）
 # 

  使用bitSet的方案后，任务之前的比较，就变成是bitset间的比较,测试数据为20个任务（每个任务的最大id为100000000，位12.5M），从redis中取出来，然后进行过滤,消耗时间为5000s,主要的消费时间在redis的io中，过滤为毫秒级，评估500个活动，大概耗时20min（45个线程）
