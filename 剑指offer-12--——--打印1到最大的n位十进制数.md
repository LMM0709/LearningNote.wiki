大数加法问题
//在字符串上模拟数字加法，解决大数问题
	public static void print1ToMaxofNDigits(int n){
		 if(n<0){
			 return;
		 }
		 char [] number= new char[n];
		 for(int i=0;i<n;i++){
			 number[i]='0';
		 }
		 
		 while(!increment(number)){
			 printNumber(number);
		 }
	}
	
	/**
	 * 打印number代表的数字
	 * @param number
	 */
	private static void printNumber(char[] number) {
		boolean isBegin0=true;
		int nLength=number.length;
		for(int i=0;i<nLength;i++){
			if (number[i]!='0'&&isBegin0) {
				isBegin0=false;
			}
			if (!isBegin0) {
				System.out.print(number[i]);
			}
		}
		System.out.println();
	}
	/**
	 * number自增
	 * @param number
	 * @return
	 */
	private static boolean increment(char[] number) {
		boolean isOverflow=false;	//是否达到最大值
		int nTakeOver=0;	//表示进位
		int nLength=number.length;	//number位数
		
		//number加1
		for(int i=nLength-1;i>=0;i--){
			int nSum=number[i]-'0'+nTakeOver;
			if(i==nLength-1){	//最低位
				nSum++;
			}
			if(nSum>=10){		//产生进位
				if (i==0) {		//产生进位的是最高位，证明已经打印完所有数了
					isOverflow=true;
				}else{			//产生进位的不是最高位
					nSum-=10;
					nTakeOver=1;
					number[i]=(char)('0'+nSum);
				}
			}else{
				number[i]=(char)('0'+nSum);
				break;
			}
		}
		return isOverflow;
	}

//解法2：全排列思想