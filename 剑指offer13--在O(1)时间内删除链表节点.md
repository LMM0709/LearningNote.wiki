与链表相关的操作注意：链表的头结点。1.只是指向第一个元素的指针。 2.是一个结点，其value为空，其next指向链表中第一个元素

java实现与C不同之处在于：
* 链表节点表示：C语言是结构体，java是静态内部类；
* 方法返回值：C语言没有返回值，java有返回值(删除节点后的头结点)；这是因为在Java中对象作为参数传递时，是把对象在内存中的地址拷贝了一份传给了参数，如果删除的结点是头结点，如果不采用返回值的方式，那么头结点永远删除不了

问题分析：

* 1.是否有空的？链表是否为空？删除的结点是否为空？
* 2.删除的是中间结点
* 3.删除的是尾结点(两种情况 A:链表只有一个结点，删除的既是尾结点又是头结点; B:链表有多个结点，删除的是尾结点)  

代码：

      public static class ListNode{
		int element;
		ListNode next;
	  }
	
	public static ListNode deleteNode(ListNode head,ListNode toBeDeleted){
		if(head==null||toBeDeleted==null){
			return head;
		}
		if(toBeDeleted.next!=null){
			toBeDeleted.element=toBeDeleted.next.element;
			toBeDeleted.next=toBeDeleted.next.next;
			return head;
		}else{
			if(head==toBeDeleted){
				return head.next;
			}else{
				ListNode temp=head;
				while(temp.next!=toBeDeleted){
					temp=temp.next;
				}
				temp.next=null;
				return head;
			}
		}
		
	}

                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           