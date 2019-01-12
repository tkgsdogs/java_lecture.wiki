~~~
package lecture20190105;

public class lecture01 {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		// 이 부분을 주석 처리 해서 프로그램이 정상적으로 실행되도록 만들어 보세요.
		System.out.println("Helloworld");
		
	}

}


package lecture20190105;

public class lecture02 {
	public static void main(String[] args) {

		// 정수를 담는 변수, count를 선언하고 여기에 10을 저장한다.???
		int count = 10;

		// 실수를 담는 변수, average를 선언하고 여기에 11.1을 저장>
		double average = 11.1;

		System.out.println(count);
		System.out.println(average);

	}
}



package lecture20190105;

//상수 - 실습

public class lecture03 {
	public static void main(String[] args) {
		int a = 14; // 정수형변수 a를 선언, 20으로 초기화

		System.out.println(a); // 변수 a를 콘솔에 출력
		final double pi = 3.14;
		// pi = 3; pi는 상수로 선언되었기 때문에 변경이 불가능하다.
		System.out.println(pi);
	}
}



package lecture20190105;

//산수연산자 실습

public class lecture04 {
	public static void main(String[] args) {
		// 정수형 변수 2개를 선언해라, num1, num2
		int num1 = 50;
		int num2 = 14;
		int sum = num1 + num2;
		int div = num1 / num2;
		int div2 = num1 % num2;
		int mul = num1 * num2;
		int minus = num1 - num2;
		System.out.println("plus =" + sum);
		System.out.println("division =" + div);
		System.out.println("multiplication =" + mul);
		System.out.println("minus =" + minus);
	}
}

~~~