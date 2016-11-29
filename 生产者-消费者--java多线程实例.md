问题重述：
生产者生产数据放到缓冲区，消费者从缓冲区中消费数据。要保证生产者不会在缓冲区满时加入数据，消费者也不会在缓冲区中空时消耗数据。
### 解决方案1：
对于生产者来说：生产数据，放入缓冲区之前先判断缓冲区是否有空间，如果没有就sleep；如果缓冲区之前为空，消费者可能是sleep状态，需要唤醒
对于消费者来说：从缓冲区取出数据之前先判断缓冲区是否有数据，如果没有就sleep；如果缓冲区是满的，生产者可能是sleep状态，需要唤醒
方案1可能会导致死锁：当判断消费者从缓冲区没有数据之后，sleep之前，CPU执行生产者，生产者产生一条数据，唤醒消费者，但其实消费者还没有执行sleep，等到CPU真正去执行消费者sleep之后，因为生产者已经执行wakeup了，消费者就会一直sleep，生产者等到缓冲区满的时候也会sleep，就会进入死锁状态，互相等待对方唤醒。
造成方案1死锁的原因：消费者只能被生产者在 判断缓冲区之前是不是为空 时唤醒
### 解决方案2
使用信号灯fillCount 和 emptyCount。fillCount 用于记录缓冲区中将被读取的数据项数（实际上就是有多少数据项在缓冲区里），emptyCount 用于记录缓冲区中空闲空间数。当有新数据项被放入缓冲区时，fillCount 增加，emptyCount 减少。如果在生产者尝试减少 emptyCount 的时候发现其值为零，那么生产者就进入休眠。等到有数据项被消耗，emptyCount 增加的时候，生产者才被唤醒。消费者的行为类似。
但方案2在只有一个生产者和一个消费者时能解决问题。对于多个生产者或者多个消费者共享缓冲区的情况，该算法也会导致竞争条件，出现两个或以上的线程同时读或写同一个缓冲区槽的情况。
### 解决方案3
针对方案2，保证同一时刻只有一个生产者能够执行“向缓冲区添加数据”，只有一个消费者能够执行“从缓冲区取出数据”。加锁。
### java 代码
针对这三个解决方案，防止死锁的两个点，一是消费者、生产者唤醒条件不能唯一，添加取出数据时要保证同步。
public class Godown {
	public static final int max_size = 100; //最大库存量 
        public int curnum;     //当前库存量 
        public static void main(String[] args) { 
        Godown godown = new Godown(30); 
        Consumer c1 = new Consumer(50, godown); 
        Consumer c2 = new Consumer(20, godown); 
        Consumer c3 = new Consumer(30, godown); 
        Producer p1 = new Producer(10, godown); 
        Producer p2 = new Producer(10, godown); 
        Producer p3 = new Producer(10, godown); 
        Producer p4 = new Producer(10, godown); 
        Producer p5 = new Producer(10, godown); 
        Producer p6 = new Producer(10, godown); 
        Producer p7 = new Producer(80, godown); 

        c1.start(); 
        c2.start(); 
        c3.start(); 
        p1.start(); 
        p2.start(); 
        p3.start(); 
        p4.start(); 
        p5.start(); 
        p6.start(); 
        p7.start(); 
        } 
    Godown() { 
    } 

    Godown(int curnum) { 
            this.curnum = curnum; 
    } 

    /** 
     * 生产指定数量的产品 
     * 
     * @param neednum 
     */ 
    public synchronized void produce(int neednum) { 
            //测试是否需要生产 
            while (neednum + curnum > max_size) { 
                    System.out.println("要生产的产品数量" + neednum + "超过剩余库存量" + (max_size - curnum) + "，暂时不能执行生产任务!"); 
                    try { 
                            //当前的生产线程等待 
                            wait(); 
                    } catch (InterruptedException e) { 
                            e.printStackTrace(); 
                    } 
            } 
            //满足生产条件，则进行生产，这里简单的更改当前库存量 
            curnum += neednum; 
            System.out.println("已经生产了" + neednum + "个产品，现仓储量为" + curnum); 
            //唤醒在此对象监视器上等待的所有线程 
            notifyAll(); 
    } 

    /** 
     * 消费指定数量的产品 
     * 
     * @param neednum 
     */ 
    public synchronized void consume(int neednum) { 
            //测试是否可消费 
            while (curnum < neednum) { 
                System.out.println("要消费的产品数量" + neednum + "库存量" + curnum + "，暂时不能执行生产任务!"); 
                    try { 
                            //当前的生产线程等待 
                            wait(); 
                    } catch (InterruptedException e) { 
                            e.printStackTrace(); 
                    } 
            } 
            //满足消费条件，则进行消费，这里简单的更改当前库存量 
            curnum -= neednum; 
            System.out.println("已经消费了" + neednum + "个产品，现仓储量为" + curnum); 
            //唤醒在此对象监视器上等待的所有线程 
            notifyAll(); 
    } 
} 

/** 
* 生产者 
*/ 
	class Producer extends Thread { 
		private int neednum;                //生产产品的数量 
		private Godown godown;            //仓库 

		Producer(int neednum, Godown godown) { 
            this.neednum = neednum; 
            this.godown = godown; 
		} 

		public void run() { 
            //生产指定数量的产品 
            godown.produce(neednum); 
		} 
} 

/** 
* 消费者 
*/ 
	class Consumer extends Thread { 
		private int neednum;                //生产产品的数量 
		private Godown godown;            //仓库 

		Consumer(int neednum, Godown godown) { 
			this.neednum = neednum; 
            this.godown = godown; 
		} 

		public void run() { 
            //消费指定数量的产品 
            godown.consume(neednum); 
		} 
}

