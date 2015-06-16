Epidemic
====

修复Bug
----
 * 确认包丢包问题    
   问题描述：以DTN2为源节点，bytewalla为目的节点的多跳数据传输时，如果bytewalla有一个废弃的Linker。那么DTN2发送的 要求回复确认的bundle在被bytewalla收到后，所回复的确认bundle无法发送到DTN2。   
    
   问题分析：（由于DTN2的flood算法发送出来的bundle的singleton_dest_变量为true，而bytewalla发送出来的singleton_dest变量为false。）bytewalla在收到DTN2发送生成的确认bundle的singleton_dest为true，而且它的action为forward_action，从而在BundleRouter类的should_fwd函数里面判断它的发送日志是否发送过。因此，bytewalla只会将它发送给一个邻居。由于bytewalla里面是两个link，其中一个是不可用的，才会出现丢失前两个确认，后面的就正常发送了（前面的确认发送给了不可用的link，然后系统判断出link不可用，将其状态设置为unavailable）。   
    
   问题解决：由于bundle singleton_dest的不同难以统一，从逻辑上来讲，bytewalla的epidemic路由算法中，它的每个router的action应该是copy_action，因此只要在epidemicBundleRouter里面重载handle_link_create方法，将父类的addRouter()方法改写下，让其的action为copy_action即可解决该问题。   

