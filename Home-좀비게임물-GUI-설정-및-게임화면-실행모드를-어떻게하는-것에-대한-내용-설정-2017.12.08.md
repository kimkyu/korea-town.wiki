# 좀비러닝 게임 (총알을 피하면서 총알이 맞으면 게임이 Lose 되고 안맞으면 Win 되는 것을 만드는 것이 목표)

1. 첫번째 목표 게임 실행화면 구동하는 방법알기
# 메인함수를 통하여 실행화면 고정값을 어떻게 할 것인가를 알아내는 것! 파악하기
package zombi_best_1;

public class Main {
   
	public static final int SCREEN_WIDTH = 1280;  //공동적으로 화면을 고정시켜서 나오게해주는것.
	public static final int SCREEN_HEIGHT = 720;
	
	public static void main(String[] args) {
		new ZombiBeat();
	}
}

# ZombiBeat라는 Class 를 만들어서 화면의 전체적인 설정 구동하기
package zombi_best_1;

import javax.swing.JFrame; //ctrl+shift+o를 통한 JFrame 라이브러리 등록

public class ZombiBeat extends JFrame{ //JFrame이라는 게임실행 화면을 구동시키기 위한 것을 인식
  public ZombiBeat() {	  
	  * setTitle("Zombi Beat"); //생성자에 setTitle를 통하여 좀비비트가 구동되게 해줌.
	  * setSize(Main.SCREEN_WIDTH, Main.SCREEN_HEIGHT); //setSize를 통한 게임화면 고정
	  * setResizable(false);  //실행자가 임의적으로 변경이 가능하지 않도록 고정
	  * setLocationRelativeTo(null); //게임 실행화면이 정중앙으로 뜨게 해주는 것
	  * setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
 //게임프로그램을 끄면 게임창이 전부다 꺼지게 해주는 것 안하면은 꺼도 프로그램이 계속 실행이 된다.
	  	setVisible(true); //우리들의 눈에 게임창이 보이게 해주는 것
  }
}

