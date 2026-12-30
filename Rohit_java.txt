import java.util.*;
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
class app
{
	private String username="Gamya";
	private String pw="gamya123";
	private long phno =9491888793l;
	void s1(String username)
	{
		this.username=username;
	}
	void s2(String pw)
	{
		this.pw=pw;
	}
	void s3(long phno)
	{
		this.phno=phno;
	}
	String g1()
	{
		return username;
	}
	String g2()
	{
		return pw;
	}
	long g3()
	{
		return phno;
	}
}
class Main
{
	static Scanner sc=new Scanner(System.in);
	static app x=new app();
	
	// colors
	static final String red = "\u001B[31m";
	static final String green  = "\u001B[32m";
	static final String  magent = "\u001B[95m";
	static final String blue = "\u001B[34m";
	static final String purple = "\u001B[35m";
	static final String cyan = "\u001B[36m";
	static final String black = "\u001B[30m";
	static final String yellow = "\u001B[93m";
    static final String white = "\033[0;37m";

	//color reset
	static final String reset = "\u001B[0m";
	

    //bright colors
    static final String redbr = "\033[0;91m";  
    static final String greenbr = "\033[0;92m"; 
    static final String whitebr = "\033[0;97m";

    //bright high intensity
    static final String redbri = "\033[1;91m";   // RED
    static final String greenbri = "\033[1;92m";
	static final String bluebri = "\033[0;94m"; 

	//Background colors
	static final String bwhite = "\u001B[107m";
	static String bgreen="\u001B[42m";
	static String byellow="\u001B[43m";
	static String bblue="\u001B[44m";
	static String bpurple="\u001B[45m";
	static String bcyan="\u001B[46m";
	static String change="\u001B[7m";
	static String thick="\u001B[1m";


	//background color reset
	static String breset = "\u001B[49m";

	//underline
	static final String ul = "\u001B[4m";

	//underline reset
	static final String rstul = "\u001B[24m";

	//blinking 
	static final String blink="\u001B[5m";

	//reset blinking
	static final String rstblink = "\u001B[0m";

	//italic
	static final String ital = "\u001B[3m";

	
	static String bold="\u001B[1m";
	static String whitebg="\u001B[47m";
	static String back ="\u001B[30m";
	static int c=0;
	public static void main(String[]args)
	{
		System.out.println();
		System.out.println(ital+magent+blink+"\t\t\t\t\t\t\t\u2591\u2592\u2588\u2591\u2591\u2592\u2588\u2591\u2592\u2588\u2580\u2580\u2580\u2591\u2592\u2588\u2591\u2591\u2591\u2591\u2592\u2588\u2580\u2580\u2584\u2591\u2592\u2588\u2580\u2580\u2580\u2588\u2591\u2592\u2588\u2580\u2584\u2580\u2588\u2591\u2592\u2588\u2580\u2580\u2580\u2591\u2591\u2591\u2580\u2580\u2588\u2580\u2580\u2591\u2592\u2588\u2580\u2580\u2580\u2588\r\n" + //
                    "\t\t\t\t\t\t\t\u2591\u2592\u2588\u2592\u2588\u2592\u2588\u2591\u2592\u2588\u2580\u2580\u2580\u2591\u2592\u2588\u2591\u2591\u2591\u2591\u2592\u2588\u2591\u2591\u2591\u2591\u2592\u2588\u2591\u2591\u2592\u2588\u2591\u2592\u2588\u2592\u2588\u2592\u2588\u2591\u2592\u2588\u2580\u2580\u2580\u2591\u2591\u2591\u2591\u2592\u2588\u2591\u2591\u2591\u2592\u2588\u2591\u2591\u2592\u2588\r\n" + //
                    "\t\t\t\t\t\t\t\u2591\u2592\u2580\u2584\u2580\u2584\u2580\u2591\u2592\u2588\u2584\u2584\u2584\u2591\u2592\u2588\u2584\u2584\u2588\u2591\u2592\u2588\u2584\u2584\u2580\u2591\u2592\u2588\u2584\u2584\u2584\u2588\u2591\u2592\u2588\u2591\u2591\u2592\u2588\u2591\u2592\u2588\u2584\u2584\u2584\u2591\u2591\u2591\u2591\u2592\u2588\u2591\u2591\u2591\u2592\u2588\u2584\u2584\u2584\u2588\r\n" + //
                    "");    
			

		System.out.println(blink+purple+"\t\t\t\t\t\t\u2591\u2580\u2580\u2588\u2580\u2580\u2591\u2592\u2588\u2591\u2592\u2588\u2591\u2592\u2588\u2580\u2580\u2580\u2591\u2591\u2591\u2592\u2588\u2580\u2580\u2588\u2591\u2592\u2588\u2580\u2580\u2580\u2591\u2592\u2588\u2580\u2580\u2584\u2591\u2592\u2588\u2580\u2580\u2580\u2591\u2592\u2588\u2580\u2580\u2580\u2591\u2592\u2588\u2580\u2580\u2584\u2591\u2580\u2580\u2588\u2580\u2580\u2591\u2591\u2591\u2592\u2588\u2580\u2584\u2580\u2588\u2591\u2580\u2588\u2580\u2591\u2580\u2584\u2591\u2584\u2580\r\n" + //
                    "\t\t\t\t\t\t\u2591\u2591\u2592\u2588\u2591\u2591\u2591\u2592\u2588\u2580\u2580\u2588\u2591\u2592\u2588\u2580\u2580\u2580\u2591\u2591\u2591\u2592\u2588\u2584\u2584\u2588\u2591\u2592\u2588\u2580\u2580\u2580\u2591\u2592\u2588\u2584\u2584\u2580\u2591\u2592\u2588\u2580\u2580\u2591\u2591\u2592\u2588\u2580\u2580\u2580\u2591\u2592\u2588\u2591\u2591\u2591\u2591\u2591\u2592\u2588\u2591\u2591\u2591\u2591\u2591\u2592\u2588\u2592\u2588\u2592\u2588\u2591\u2592\u2588\u2591\u2591\u2591\u2592\u2588\u2591\u2591\r\n" + //
                    "\t\t\t\t\t\t\u2591\u2591\u2592\u2588\u2591\u2591\u2591\u2592\u2588\u2591\u2592\u2588\u2591\u2592\u2588\u2584\u2584\u2584\u2591\u2591\u2591\u2592\u2588\u2591\u2591\u2591\u2591\u2592\u2588\u2584\u2584\u2584\u2591\u2592\u2588\u2591\u2592\u2588\u2591\u2592\u2588\u2591\u2591\u2591\u2591\u2592\u2588\u2584\u2584\u2584\u2591\u2592\u2588\u2584\u2584\u2580\u2591\u2591\u2592\u2588\u2591\u2591\u2591\u2591\u2591\u2592\u2588\u2591\u2591\u2592\u2588\u2591\u2584\u2588\u2584\u2591\u2584\u2580\u2592\u2580\u2584\r\n" + //
                    "");	
		System.out.printf(""+reset);
		System.out.println();
		try{
			Thread.sleep(2000);
		}
		catch(InterruptedException e)
		{
		}
		details();
		if(c==0)
		{
		System.out.println(redbri+blink+"\t\t\t\t\t\t\t\t\u275A\u2588\u2550\u2550Play a Game and win Exciting Offers\u2550\u2550\u2588\u275A");
		game.main(args);
		System.out.println(greenbri+"\t\t\t\t\t\t\t\t                                   \u2584\u2584  \r\n" + //
                                    "\t\t\t\t\t\t\t\t\u2580\u2588\u2588\u2588\u2580\u2580\u2580\u2588\u2588\u2588                       \u2580\u2588\u2588\u2588  \r\n" + //
                                    "\t\t\t\t\t\t\t\t  \u2588\u2588    \u2580\u2588                         \u2588\u2588  \r\n" + //
                                    "\t\t\t\t\t\t\t\t  \u2588\u2588   \u2588   \u2584\u2588\u2588\u2580\u2588\u2588\u2584  \u2584\u2588\u2588\u2580\u2588\u2588\u2584   \u2584\u2588\u2580\u2580\u2588\u2588\u2588  \r\n" + //
                                    "\t\t\t\t\t\t\t\t  \u2588\u2588\u2580\u2580\u2588\u2588  \u2588\u2588\u2580   \u2580\u2588\u2588\u2588\u2588\u2580   \u2580\u2588\u2588\u2584\u2588\u2588    \u2588\u2588  \r\n" + //
                                    "\t\t\t\t\t\t\t\t  \u2588\u2588   \u2588  \u2588\u2588     \u2588\u2588\u2588\u2588     \u2588\u2588\u2588\u2588\u2588    \u2588\u2588  \r\n" + //
                                    "\t\t\t\t\t\t\t\t  \u2588\u2588      \u2588\u2588\u2584   \u2584\u2588\u2588\u2588\u2588\u2584   \u2584\u2588\u2588\u2580\u2588\u2588    \u2588\u2588  \r\n" + //
                                    "\t\t\t\t\t\t\t\t\u2584\u2588\u2588\u2588\u2588\u2584     \u2580\u2588\u2588\u2588\u2588\u2588\u2580  \u2580\u2588\u2588\u2588\u2588\u2588\u2580  \u2580\u2588\u2588\u2588\u2588\u2580\u2588\u2588\u2588\u2584\r\n" + //
                                    "\t\t\t\t\t\t\t\t                                       \r\n" + //
                                    "\t\t\t\t\t\t\t\t                                       \r\n" + //
                                    "");
		System.out.println(bluebri+"\t\t\t\t\t\t\t              \u2584\u2584                                        \r\n" + //
                            "\t\t\t\t\t\t\t \u2588\u2588\u2588\u2580\u2580\u2588\u2588\u2580\u2580\u2588\u2588\u2588 \u2588\u2588        \u2580\u2588\u2588\u2588                \u2588\u2588          \r\n" + //
                            "\t\t\t\t\t\t\t \u2588\u2580   \u2588\u2588   \u2580\u2588             \u2588\u2588                \u2588\u2588          \r\n" + //
                            "\t\t\t\t\t\t\t      \u2588\u2588    \u2580\u2588\u2588\u2588  \u2584\u2588\u2588\u2580\u2588\u2588  \u2588\u2588  \u2584\u2588\u2588\u2580  \u2584\u2584\u2588\u2580\u2588\u2588\u2588\u2588\u2588\u2588\u2588\u2588 \u2584\u2588\u2588\u2580\u2588\u2588\u2588\r\n" + //
                            "\t\t\t\t\t\t\t      \u2588\u2588      \u2588\u2588 \u2588\u2588\u2580  \u2588\u2588  \u2588\u2588 \u2584\u2588    \u2584\u2588\u2580   \u2588\u2588 \u2588\u2588   \u2588\u2588   \u2580\u2580\r\n" + //
                            "\t\t\t\t\t\t\t      \u2588\u2588      \u2588\u2588 \u2588\u2588       \u2588\u2588\u2584\u2588\u2588    \u2588\u2588\u2580\u2580\u2580\u2580\u2580\u2580 \u2588\u2588   \u2580\u2588\u2588\u2588\u2588\u2588\u2584\r\n" + //
                            "\t\t\t\t\t\t\t      \u2588\u2588      \u2588\u2588 \u2588\u2588\u2584    \u2584 \u2588\u2588 \u2580\u2588\u2588\u2584  \u2588\u2588\u2584    \u2584 \u2588\u2588   \u2588\u2584   \u2588\u2588\r\n" + //
                            "\t\t\t\t\t\t\t    \u2584\u2588\u2588\u2588\u2588\u2584  \u2584\u2588\u2588\u2588\u2588\u2584\u2588\u2588\u2588\u2588\u2588\u2580\u2584\u2588\u2588\u2588\u2588\u2584 \u2588\u2588\u2584\u2584 \u2580\u2588\u2588\u2588\u2588\u2588\u2580 \u2580\u2588\u2588\u2588\u2588\u2588\u2588\u2588\u2588\u2588\u2588\u2580\r\n" + //
                            "\t\t\t\t\t\t\t                                                        \r\n" + //
                            "\t\t\t\t\t\t\t                                                        \r\n" + //
                            "");
			while(true)
			{
			System.out.println();
			System.out.println(greenbri+"\t\t\t\t\t\t\t\t\t Food           .....>Select 1");
			System.out.println(bluebri+"\t\t\t\t\t\t\t\t\t Ticket Booking .....>Select 2");
			//System.out.println(redbri+"\t\t\t\t\t\t\t\t\t Recharge       .....>Select 3");
			System.out.println();
			System.out.println(white+"\t\t\t\t\t\t\t\t                Any Key To Exit");
			System.out.println();
			System.out.print(purple+"\t\t\t\t\t\t\t\t\t Enter Your Choise: "+reset);
			int z1=sc.nextInt();
			//int z=Integer.parseInt(sc.nextLine());
			if(z1==1)
			{
				food.main(args);
			}
			else if(z1==2)
			{
				Tickets.main(args);
			}
			else
			{
				conclusion.main(args);
				break;
			}
			}
			
			}
			//conclusion.main(args);
	}
	static void details()
	{
		System.out.println();
		System.out.println();
		System.out.printf("%70s%n",green+ital+"\t\t\t\t\t\t\t\tAlready have an account....? press 1 to signin ");
		System.out.printf("%73s%n",red+ital+"\t\t\t\t\t\t\t\tAre you a new user.........? press 2 to sign up"+reset);
		System.out.println();
		System.out.print("\t\t\t\t\t\t\t\t\t  Enter your choise: ");
		int x2=sc.nextInt();
		if(x2==1)
		{
			login();
		}
		else if(x2==2) 
		{
			signup();
		}
		else
		{
			System.out.println("\t\t\t\t\t\t\t\t\t  Invalid User Input");System.out.println("\t\t\t\t\t\t\t\t\t  Please Provide valid Input");
			details();
		}
			
		System.out.println();
		//user u=new user();
		System.out.println();
		if(c==0)
		{
			//System.out.println("  ****************************************************************************   ");
			System.out.println();
		}
	}
	static void login()
	{
		System.out.println(blue+"\t\t\t\t\t\t\t\t\t  Enter user name and password");
		System.out.println();
		System.out.print(white+"\t\t\t\t\t\t\t\t\t  NAME    : ");
		String name=sc.next();
		System.out.print(white+"\t\t\t\t\t\t\t\t\t  PASSWORD: ");
		String pasw=sc.next();
		
		if(name.equals(x.g1()) && pasw.equals(x.g2()))
		{
			System.out.println();
			System.out.print(blue+"\t\t\t\t\t\t\t\t||>> >> -----Login Successful ----- << <<||"+reset);
		}
		else if(!(name.equals(x.g1())) || !(pasw.equals(x.g2())))
		{
			System.out.println();
			System.out.println(red+"\t\t\t\t\t\t\t\t\t  Invalid user Name or Password");
			System.out.println();
			System.out.print(blue+"\t\t\t\t\t\t\t\t\t  Enter Mobile Number: ");
			//System.out.println();
			//System.out.print(blue+"\t\t\t\t\t\t\t\t\t  MOBILE: ");
			long mobile=sc.nextLong();
			if(mobile==x.g3())
			{
				int otp=1000+(int)(Math.random()*8999);
				System.out.println(otp);
				System.out.println(green+"\t\t\t\t\t\t\t\t\t  OTP sent to your mobile  Successfully");
				System.out.println();
				System.out.print(white+"\t\t\t\t\t\t\t\t\t  Enter OTP: ");
				int a=sc.nextInt();
				if(otp==a)
				{
					System.out.println();
					System.out.println("\t\t\t\t\t\t\t\t\t  Your User Name: "+x.g1());
					System.out.println("\t\t\t\t\t\t\t\t\t  Your Password : "+x.g2());
					System.out.println();
					System.out.println();
					System.out.println(green+bold+"\t\t\t\t\t\t\t\t||>> >> -----Login Successful ----- >> <<||"+reset);
				}
				else
				{
					System.out.println();
					System.out.println(red+bold+"\t\t\t\t\t\t\t\t\t  You Entered OTP is Wrong"+reset);
					System.out.println();
					System.out.println(white+"\t\t\t\t\t\t\t\t\t  press 1 to login \npress any key to exit");
					int x1=sc.nextInt();
					if(x1==1)
					{
						login();
					}
					else
						c++;
				}
			}
			else
			{
				System.out.println();
				System.out.println(red+"\t\t\t\t\t\t\t\t\t  User not found");
				System.out.println();
				System.out.println(white+bold+"\t\t\t\t\t\t\t\t\t  Do You Wanna continue .....>Press 1");
				System.out.print(cyan+"\t\t\t\t\t\t\t\t\t  Press Any key         .....> Exit");
				int a1=sc.nextInt();
				if(a1==1)
				{
					login();
				}
				else
					c++;
			}
		}
	}
	static void signup()
	{
		
		
		System.out.println();
		//System.out.print(white+"NAME    : ");
		System.out.print(cyan+"\t\t\t\t\t\t\t\t\t  Enter Your name: ");
		x.s1(sc.next());
		//System.out.println();
		
		//System.out.print(white+"PASSWORD: ");
		System.out.print(cyan+"\t\t\t\t\t\t\t\t\t  Enter password: ");
		x.s2(sc.next());
		//System.out.println();
		while(true)
		{
			System.out.print(blue+"\t\t\t\t\t\t\t\t\t  Enter Mobile Number: ");
			x.s3(sc.nextLong());
			//System.out.println();
			int otp=1000+(int)(Math.random()*8999);
			System.out.println(otp);
			System.out.println(greenbri+"\t\t\t\t\t\t\t\t    OTP SENT TO YOUR MOBILE SUCCESSFULLY");
			System.out.println();
			System.out.print(white+"\t\t\t\t\t\t\t\t\t  Enter OTP: ");
			int a=sc.nextInt();
			System.out.println();
			if(otp==a)
			{
				System.out.println("\t\t\t\t\t\t\t\t     /~____________________________~\\ \r\n" + //
                            " \t\t\t\t\t\t\t\t    .------------------------------. \r\n" + //
                            "\t\t\t\t\t\t\t\t    (| Account Created Successfully |)\r\n" + //
                            "\t\t\t\t\t\t\t\t     '------------------------------' \r\n" + //
                            "\t\t\t\t\t\t\t\t     \\_~~~~~~~~~~~~~~~~~~~~~~~~~~~~_/ ");
				System.out.println();
				login();
				break;
			}
			else
			{
				System.out.println(red+bold+"\t\t\t\t\t\t\t\t\t  You Entered OTP is Wrong TRY AGAIN"+reset);
				System.out.println();
			}
		}
	}
}



class game
{
	static int w=0;
	public static void main(String[] args)
	{
	    String reset="\u001B[0m";
	    String bold="\u001B[1m";
	    String blink="\u001B[5m";
	    String red="\u001B[31m";
	    String green="\u001B[32m";
	     String yellow="\u001B[33m";
	    String blue="\u001B[34m";
	     String purple="\u001B[35m";
	    String cyan="\u001B[36m";
	    //String back ="\u001B[104m";
	      String whitebg="\u001B[47m";
	    Scanner sc=new Scanner(System.in);
	    Random r=new Random();
	    int num=r.nextInt(10);
		
	        int c=0;
		try{
			Thread.sleep(1000);
		}
		catch(InterruptedException e)
		{
		}
		System.out.println();
		System.out.println();
		System.out.println();
		System.out.println(whitebg+red+blink+bold+"\t\t\t\t\t\t********** WIN THE GAME AND GET 20% OFF ON ANY ITEM IN OUR WEBSITE **********"+reset);
		System.out.println();
		System.out.println();	
		try{
			Thread.sleep(1000);
		}
		catch(InterruptedException e)
		{
		}
	        System.out.println(blue+bold+"\t\t\t\t\t\t\t\t\tGUESS A NUMBER BETWEEN 0 TO 10");
		System.out.println(num);
		System.out.println(yellow+"\t\t\t\t\t\t\t\t    (You Have Only Three Chances To Win)"+reset);
		System.out.println();
	        while(true){
	            c++;
		System.out.print("\t\t\t\t\t\t\t\t\tEnter Your Number: ");
    	        int n=sc.nextInt();
		
    	        if(n==num)
    	        {
		    try{
			Thread.sleep(2000);
		}
		catch(InterruptedException e)
		{
		}
		    System.out.println();
    	            System.out.println(green+"\t\t\t\t\t\t\t\t*************** YAYY YOU WON ***************");
			w++;
		    System.out.println();
    	            break;
    	        }
    	        else if(n<num)
    	        {
		    try{
			Thread.sleep(500);
		}
		catch(InterruptedException e)
		{
		}
			System.out.println();
    	            System.out.println(yellow+"\t\t\t\t\t\t\t\t\tGUESS IS TOO LOW PLEASE TRY HIGHER NUMBER"+reset);
		    System.out.println();
    	        }
    	        else{
		     try{
			Thread.sleep(500);
		}
		catch(InterruptedException e)
		{
		}
			System.out.println();
    	            System.out.println(cyan+"\t\t\t\t\t\t\t\t\tGUESS IS TOO HIGH TRY LOWER NUMBER"+reset);
	            System.out.println();
    	        }
    	        if(c==3)
    	        {
	            try{
			Thread.sleep(500);
		}
		catch(InterruptedException e)
		{
		}
			System.out.println();
    	           System.out.println(purple+"\t\t\t\t\t\t\t\t\tYOU LOOSE BETTER LUCK NEXT TIME!!"+reset);
			System.out.println();
    	            break;
    	        }
	        }
	          try{
			Thread.sleep(2000);
		}
		catch(InterruptedException e)
		{
		}
		System.out.println();
	         System.out.println(red+"\t\t\t\t\t\t\t\t\tCORRECT NUMBER: "+num+reset);
		 System.out.println();
		if(w==1)
		{
			System.out.println(yellow+blink+bold+"\t\t\t\t$$$$$$$$$$$$$$$ You Get Flat 20% OFF on any Item That  you purchase on our website $$$$$$$$$$$$$$$"+reset);
		}
		
	}
}



class conclusion
{
	static Scanner sc=new Scanner(System.in);
	static final String redbri = "\033[1;91m"; 
	static String reset="\u001B[0m";
	static String bold="\u001B[1m";
	static String blink="\u001B[5m";
	static String red="\u001B[31m";
	static String green="\u001B[32m";
	static String yellow="\u001B[33m";
	static String blue="\u001B[34m";
	static String purple="\u001B[35m";
	static String cyan="\u001B[36m";
	static String white="\u001B[37m";
	static String whitebg="\u001B[47m";
	static String back ="\u001B[30m";
	public static void main(String[]args)
	{
		//System.out.println();
		//System.out.println();
		System.out.println();
		System.out.println();
		try{
			Thread.sleep(2000);
		}
		catch(InterruptedException e)
		{
		}
		System.out.println("\t\t\t\t\t\t\t---------->>ThankYou For Choosing Our Online Portal<<----------");
		
		try{
			Thread.sleep(2000);
		}
		catch(InterruptedException e)
		{
		}
		System.out.println();
		System.out.println();
		System.out.println(purple+"\t\t\t\t\t\t\t     Rate your experience upon the Scale from 1-5");
		System.out.println();
		System.out.println(white+"\t\t\t\t\t\t\t\t\t  1-Great");
		System.out.println(red+"\t\t\t\t\t\t\t\t\t  2-Fantastic");
		System.out.println(cyan+"\t\t\t\t\t\t\t\t\t  3-Marvelous");
		System.out.println(purple+"\t\t\t\t\t\t\t\t\t  4-Extraordinary");
		System.out.println(blue+"\t\t\t\t\t\t\t\t\t  5-Remarkable");
		System.out.println();
		System.out.print(green+"\t\t\t\t\t\t\t\t\tEnter Your Choice: ");
		int a2=sc.nextInt();
		System.out.println();
		try{
			Thread.sleep(2000);
		}
		catch(InterruptedException e)
		{
		}
		System.out.println(green+bold+blink+whitebg+"\t\t\t\t\t\t-+-+-+-+-+-+-+-+-+-+THANK YOU FOR YOUR VALUABLE FEEDBACK+-+-+-+-+-+-+-+-+-+"+reset);
		try{
			Thread.sleep(2000);
		}
		catch(InterruptedException e)
		{
		}
		System.out.println();
       System.out.println (cyan+blink+ "\t\t\t\t\t __      __  _____    _____   _____   _______               _____              _____   _   _        ");
       System.out.println ("\t\t\t\t\t \\ \\    / / |_   _|  / ____| |_   _| |__   __|     /\\      / ____|     /\\     |_   _| | \\ | |   ") ;
       System.out.println ("\t\t\t\t\t  \\ \\  / /    | |   | (___     | |      | |       /  \\    | |  __     /  \\      | |   |  \\| |   ") ;
       System.out.println ("\t\t\t\t\t   \\ \\/ /     | |    \\___ \\    | |      | |      / /\\ \\   | | |_ |   / /\\ \\     | |   | . ` |") ;
       System.out.println ("\t\t\t\t\t    \\  /     _| |_   ____) |  _| |_     | |     / ____ \\  | |__| |  / ____ \\   _| |_  | |\\  |    ") ;
       System.out.println ("\t\t\t\t\t     \\/     |_____| |_____/  |_____|    |_|    /_/    \\_\\  \\_____| /_/    \\_\\ |_____| |_| \\_| "+reset) ;
       System.out.println ();
		//System.out.println(redbri+blink+whitebg+"\t\t\t\t\t\t\t\t\t\u2588\u2593\u2592\u2592\u2591\u2591\u2591Visit Again\u2591\u2591\u2591\u2592\u2592\u2593\u2588"+reset);
	}
}










//import java.util.*;
class food extends game
{
	static final String redbri = "\033[1;91m"; 
	static String reset="\u001B[0m";
	static String bold="\u001B[1m";
	static String blink="\u001B[5m";
	static final String ital = "\u001B[3m";
	static String red="\u001B[31m";
	static String green="\u001B[32m";
	static String yellow="\u001B[33m";
	static String blue="\u001B[34m";
	static String purple="\u001B[35m";
	static String cyan="\u001B[36m";
	static String white="\u001B[37m";
	static String whitebg="\u001B[47m";
	static String cyanbg="\u001B[46m";
	//static String whitebg="\u001B[47m";
	static String back ="\u001B[30m";
	static String yellowbg="\u001B[43m";
	static Scanner sc=new Scanner(System.in);
	static int amount=0;
	public static void main(String[] args)
	{
		System.out.println();
		System.out.println();
		System.out.println();
		System.out.println();
		System.out.println();
		try{
			Thread.sleep(1000);
		}
		catch(InterruptedException e)
		{
		}
		System.out.println();
        
       System.out.printf("%104s%n",blue+"  ***************************  "+reset);
       System.out.println("\t\t\t\t\t\t\t\t  |                          |        ");
       System.out.printf("%114s%n",yellowbg+red+blink+bold+"WELCOME TO CV FOOD COURT"+reset);
       System.out.println("\t\t\t\t\t\t\t\t  |                          |        ");
       System.out.printf("%104s%n",blue+"  **************************** "+reset);
	        System.out.println();
		System.out.println();
		try{
			Thread.sleep(400);
		}
		catch(InterruptedException e)
		{
		}
		System.out.println();
		System.out.println(redbri+"\t\t\t\t\t FOOD MAY BE ESSENTIAL AS FUEL FOR THE BODY,BUT GOOD FOOD IS FUEL FOR THE SOUL"+reset);
		System.out.println();
		System.out.println(blink+"\t\t\t\t Don't Waste food Because So many needy hands are Waiting for it,sleeping with empty stomach."+reset);
		System.out.println();
		foodselection();
		if(amount==0)
		{
			try{
			Thread.sleep(1000);
		}
		catch(InterruptedException e)
		{
		}
			System.out.println();
        		System.out.println();
			System.out.println(yellowbg+blue+bold+"\t\t\t\t\t <><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><>"+reset);
			System.out.println("\t\t\t\t\t  >>>>>>>>>>>>>> Thanks for visiting our portal Have a Good Day <<<<<<<<<<<<<");
			System.out.println(yellowbg+blue+bold+"\t\t\t\t\t ><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><"+reset);
		}
		else
		{
        		LocalDate dateObj = LocalDate.now();
        		DateTimeFormatter formatter = DateTimeFormatter.ofPattern("MM/dd/yyyy");
        		String date = dateObj.format(formatter);
			System.out.println();
       			System.out.println("\t\t\t\t\t\t\t\tDate: "+date);
			
			if(w!=0)
			{
				System.out.println();
				System.out.println(white+"\t\t\t\t\t\t\t\t-----------------------------------------------");
				System.out.println("\t\t\t\t\t\t\t\t| Amount                        = "+amount+"         |");
				int x3=(amount*20/100);
				int x4=(amount-x3);
				int x2=(amount*15/100);
				//System.out.println((x1+x2+30));
				System.out.println("\t\t\t\t\t\t\t\t| Discount Prize(on gaming)     = -"+(amount-x4)+"/-       |");
				System.out.println("\t\t\t\t\t\t\t\t| GST Amount                    = "+(x2)+"/-        |");
				System.out.println("\t\t\t\t\t\t\t\t| Delivery Charges              = 30          |");
				//System.out.println();
				System.out.println(white+"\t\t\t\t\t\t\t\t-----------------------------------------------");
				System.out.println(cyan+"\t\t\t\t\t\t\t\tTotal Amount                = "+((amount+x2+30)-(amount-x4))+"/-");
				System.out.println();
			}
			else
			{
				System.out.println();
				System.out.println(white+"\t\t\t\t\t\t\t\t------------------------------------");
				System.out.println("\t\t\t\t\t\t\t\t| Amount             = "+amount+"        |");
				int x2=(amount*20/100);
				System.out.println("\t\t\t\t\t\t\t\t| GST Amount        = "+(x2)+"/-       |");
				System.out.println("\t\t\t\t\t\t\t\t| Delivery Charges  = 30          |");
				System.out.println("\t\t\t\t\t\t\t\t|                                 | ");
				System.out.println(white+"\t\t\t\t\t\t\t\t------------------------------------");
				System.out.println(cyan+"\t\t\t\t\t\t\t\tTotal Amount       = "+(amount+x2+30)+"/-"+reset);
			}
			System.out.println();
			System.out.println();
			System.out.println("\t\t\t\t\t\t\t\t\tSelect Your Payment Method");
			System.out.println();
			System.out.println(redbri+"\t\t\t\t\t\t             1. PhonePe          2.Google pay          3.Paytm          ");
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t\t\tEnter Choise: ");
			int a3=sc.nextInt();
			while(true)
			{
				if(a3==1 || a3==2 || a3==3)
				{
					System.out.print(yellow+"\t\t\t\t\t\t\t\t\tEnter PIN Number: ");
					int a1=sc.nextInt();
					break;
				}
				else
				{
					System.out.print(yellow+"\t\t\t\t\t\t\t\t\tInvalid User Input...Provide Valid: ");
				}
			
			}
			System.out.println();
			System.out.println();
			System.out.println(green+"\t\t\t\t\t\t\t\t\tTransaction Successful");
			System.out.println();
			System.out.println(yellowbg+blue+bold+"\t\t\t\t\t <><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><>"+reset);
			System.out.println(blue+green+"\t\t\t\t\t >>>>>>>>>>>>>>>>>>>>>>>Thanks visit again<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<"+reset);
			System.out.println(yellowbg+blue+bold+"\t\t\t\t\t <><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><><>"+reset);
			try{
			Thread.sleep(4000);
		}
		catch(InterruptedException e)
		{
		}
		}
	}
	static void foodselection()
	{
		System.out.println();
		System.out.println(blue+green+"\t\t\t\t\t\t\t\t Select 1 for:-->> Biryani <<<   "+reset);
		System.out.println();
                System.out.println(blue+green+"\t\t\t\t\t\t\t\t Select 2 for:-->> veg-meals <<< "+reset);
		System.out.println();
                System.out.println(blue+green+"\t\t\t\t\t\t\t\t Select 3 for:-->> Ice-creams <<< "+reset);
		System.out.println();
                System.out.println(blue+green+"\t\t\t\t\t\t\t\t Select 4 for:-->> tiffins <<<    "+reset);
		System.out.println();
                System.out.println(blue+green+"\t\t\t\t\t\t\t\t Select 5 for:-->> Sweets  <<<    "+reset);
		System.out.println();
                System.out.println(blue+green+"\t\t\t\t\t\t\t\t select 6 for:-->> today's CV SPECIAL <<<  "+reset);
		System.out.println();
                System.out.println(blue+green+"\t\t\t\t\t\t\t\t select 7 for:-->> SWARGALOKAM <<<  "+reset);
		System.out.println();
                System.out.println(blue+red+"\t\t\t\t\t\t\t\t select 8 for Exit   "+reset);
		System.out.println();
		System.out.print("Enter Your Choise: ");
		int w1=Integer.parseInt(sc.nextLine());
		if(w1==1)
		{
			Biryani();
			System.out.println("\t\t\t\t\t\t\t\t Want to Order more.........>select 1");
			System.out.println("\t\t\t\t\t\t\t\t Want To Display Main Menu..>select 2"); 
			System.out.println("\t\t\t\t\t\t\t\t Select Any Key To Exit");
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t\t Enter Your Choise: ");
			boolean wp1=true;
			while(wp1)
			{
				int ww1=Integer.parseInt(sc.nextLine());
				if(ww1==1)
				{
					m1();
				}
				else if(ww1==2)
				{
					foodselection();
				}
				else if(ww1!=1)
				{
					//wp1=false;
					break;
				}
			}
		}
		else if(w1==2)
		{
			vegmeals();
		        System.out.println("\t\t\t\t\t\t\t\t Want to Order more.........>select 1");
			System.out.println("\t\t\t\t\t\t\t\t Want To Display Main Menu..>select 2"); 
			System.out.println("\t\t\t\t\t\t\t\t Select Any Key To Exit");
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t\t Enter Your Choise: ");
			boolean wp2=true;
			while(wp2)
			{
				int ww2=Integer.parseInt(sc.nextLine());
				if(ww2==1)
				{
					m2();
				}
				else if(ww2==2)
				{
					foodselection();
				}
				else if(ww2!=1)
				{
					//wp2=false;
					break;
				}
			}
		}
		else if(w1==3)
		{
			Icecream();
			System.out.println("\t\t\t\t\t\t\t\t Want to Order more.........>select 1");
			System.out.println("\t\t\t\t\t\t\t\t Want To Display Main Menu..>select 2"); 
			System.out.println("\t\t\t\t\t\t\t\t Select Any Key To Exit");
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t\t Enter Your Choise: ");
			boolean wp3=true;
			while(wp3)
			{
				int ww3=Integer.parseInt(sc.nextLine());
				if(ww3==1)
				{
					m3();
				}
				else if(ww3==2)
				{
					foodselection();
				}
				else if(ww3!=1)
				{
					//wp3=false;
					break;
				}
			}
		}
		else if(w1==4)
		{
			Tiffins();
			System.out.println("\t\t\t\t\t\t\t\t Want to Order more.........>select 1");
			System.out.println("\t\t\t\t\t\t\t\t Want To Display Main Menu..>select 2"); 
			System.out.println("\t\t\t\t\t\t\t\t Select Any Key To Exit");
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t\t Enter Your Choise: ");
			boolean wp4=true;
			while(wp4)
			{
				int ww4=Integer.parseInt(sc.nextLine());
				if(ww4==1)
				{
					m4();
				}
				else if(ww4==2)
				{
					foodselection();
				}
				else if(ww4!=1)
				{
					//wp4=false;
					break;
				}
			}
		}
		else if(w1==5)
		{
			Sweets();
			System.out.println("\t\t\t\t\t\t\t\t Want to Order more.........>select 1");
			System.out.println("\t\t\t\t\t\t\t\t Want To Display Main Menu..>select 2"); 
			System.out.println("\t\t\t\t\t\t\t\t Select Any Key To Exit");
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t\t Enter Your Choise: ");
			boolean wp5=true;
			while(wp5)
			{
				int ww5=Integer.parseInt(sc.nextLine());
				if(ww5==1)
				{
					m5();
				}
				else if(ww5==2)
				{
					foodselection();
				}
				else if(ww5!=1)
				{
					//wp5=false;
					break;
				}
			}
		}
		else if(w1==6)
		{
			CVSPECIAL();
			System.out.println("\t\t\t\t\t\t\t\t Want to Order more.........>select 1");
			System.out.println("\t\t\t\t\t\t\t\t Want To Display Main Menu..>select 2"); 
			System.out.println("\t\t\t\t\t\t\t\t Select Any Key To Exit");
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t\t Enter Your Choise: ");
			boolean wp6=true;
			while(wp6)
			{
				int ww6=Integer.parseInt(sc.nextLine());
				if(ww6==1)
				{
					CVSPECIAL();
				}
				else if(ww6==2)
				{
					foodselection();
				}
				else if(ww6!=1)
				{
					//wp6=false;
					break;
				}
			}
		}
		else if(w1==7)
		{
			SWARGALOKAM();
			System.out.println("\t\t\t\t\t\t\t\t Want to Order more.........>select 1");
			System.out.println("\t\t\t\t\t\t\t\t Want To Display Main Menu..>select 2"); 
			System.out.println("\t\t\t\t\t\t\t\t Select Any Key To Exit");
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t\t Enter Your Choise: ");
			boolean wp7=true;
			while(wp7)
			{
				int ww7=Integer.parseInt(sc.nextLine());
				if(ww7==1)
				{
					SWARGALOKAM();
				}
				else if(ww7==2)
				{
					foodselection();
				}
				else if(ww7!=1)
				{
					//wp7=false;
					break;
				}
			}
		}
		else if(w1!=8)
		{
			System.out.println("\t\t\t\t\t\t\t\t Invalid user Input");System.out.println("\t\t\t\t\t\t\t\t Please provide valid number");
			foodselection();
		}
	}
        static void Biryani()
	{
		try{
			Thread.sleep(1000);
		}
		catch(InterruptedException e)
		{
		}
		System.out.println();
		System.out.println(yellow+"\t\t\t\t\t\t\t ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^"+reset);
		System.out.println(whitebg+red+"\t\t\t\t\t\t\t\t~~~ SELECT THE RESTRAUNT ~~~"+reset);
		System.out.println(yellow+"\t\t\t\t\t\t\t ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^"+reset);
		System.out.println();
		System.out.println(green+"\t\t\t\t\t\t\t Select 1 for :--> Avakai-Biryani House "+reset);
		System.out.println();
		System.out.println(red+"\t\t\t\t\t\t\t Select 2 for :--> Satti-Babu Biryani "+reset);
		System.out.println();
		System.out.println(cyan+"\t\t\t\t\t\t\t Select 3 for :--> RRR Biryani "+reset);
		System.out.println();
		System.out.println(green+"\t\t\t\t\t\t\t Select 4 for :--> AKKA-BAVA Restarunt "+reset);
		System.out.println();
		System.out.println(red+"\t\t\t\t\t\t\t Select 5 for :--> MAWA-BRO Biryani "+reset);
		System.out.println();
		System.out.print("Enter Your Choise: ");
		int p=Integer.parseInt(sc.nextLine());
		if(p==1)
		{
			System.out.println();
			try{
			Thread.sleep(400);
			}
			catch(InterruptedException e)
			{
			}
			System.out.println();
			System.out.println(yellow+"\t\t\t\t\t\t\t ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~"+reset);
			System.out.println(cyan+blink+bold+"\t\t\t\t\t\t\t 	>>>>  WELCOME TO AVAKAI-BIRYANI HOUSE <<<<          "+reset);            
			System.out.println(yellow+"\t\t\t\t\t\t\t ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~"+reset);
			System.out.println();
			m1();
		}
		else if(p==2)
		{
			System.out.println();
			System.out.println();
			System.out.println(cyan+"\t\t\t\t\t\t\t ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~"+reset);
			System.out.println(red+blink+bold+"\t\t\t\t\t\t\t 	 >>>> WELCOME TO SATTI-BABU BIRYANI <<<<            "+reset);            
			System.out.println(cyan+"\t\t\t\t\t\t\t ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~"+reset);
			System.out.println();
			m1();
		}
		else if(p==3)
		{
			System.out.println();
			System.out.println();
			System.out.println(purple+"\t\t\t\t\t\t\t ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~"+reset);
			System.out.println(cyan+blink+bold+"\t\t\t\t\t\t\t 	  >>>>    WELCOME TO RRR HOUSE   <<<<       "+reset);            
			System.out.println(purple+"\t\t\t\t\t\t\t ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~"+reset);
			System.out.println();
			m1();
		}
		else if(p==4)
		{
			System.out.println();
			System.out.println();
			System.out.println(purple+"\t\t\t\t\t\t\t ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~"+reset);
			System.out.println(cyan+blink+bold+"\t\t\t\t\t\t\t 	>>>> WELCOME TO AKKA-BAVA RESTARUNT <<<<          "+reset);            
			System.out.println(purple+"\t\t\t\t\t\t\t ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~"+reset);
			System.out.println();
			m1();
		}
		else if(p==5)
		{
			System.out.println();
			System.out.println();
			System.out.println(purple+"\t\t\t\t\t\t\t ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~"+reset);
			System.out.println(cyan+blink+bold+"\t\t\t\t\t\t\t 	 >>>> WELCOME TO MAWA-BRO BIRYANI <<<<          "+reset);            
			System.out.println(purple+"\t\t\t\t\t\t\t ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~"+reset);
			System.out.println();
			m1();
		}
		else
		{
			System.out.println();
			System.out.println("\t\t\t\t\t\t\t Invalid enter please enter valid");
			System.out.println();
			 Biryani();
		}
	}
	static void m1()
	{
			System.out.println(red+"\t\t\t\t\t\t\t\t.....HERE IS THE MENU ITEMS........"+reset);
			System.out.println();
			System.out.println("\t\t\t\t\t\t\t ******************* Biryani's ***********************");
			System.out.println();
			System.out.println("\t\t\t\t\t\t\t Select 1 for chicken biryani-------------------= 199/-");
			System.out.println("\t\t\t\t\t\t\t Select 2 for Mutton biryani--------------------= 299/-");
			System.out.println("\t\t\t\t\t\t\t Select 3 for Egg biryani ----------------------= 149/-");
			System.out.println("\t\t\t\t\t\t\t Select 4 for special Mixed biryani-------------= 399/-");
			System.out.println("\t\t\t\t\t\t\t Select 5 for Prawns biryani--------------------= 299/-");
			System.out.println();
			System.out.println("\t\t\t\t\t\t\t ********************* Starters ***********************");
			System.out.println();
			System.out.println("\t\t\t\t\t\t\t Select 6 for chicken lollipops------------------=119/-");
			System.out.println("\t\t\t\t\t\t\t Select 7 for Apollo fish-----------------------= 299/-");
			System.out.println("\t\t\t\t\t\t\t Select 8 for chillichicken---------------------= 179/-");
			System.out.println("\t\t\t\t\t\t\t Select 9 for chicken 65------------------------= 149/-");
			System.out.println("\t\t\t\t\t\t\t select 10 for Exit");
			System.out.print("Enter Your Choise: ");
			int w2=Integer.parseInt(sc.nextLine());
			if(w2==1)
			{
				System.out.println();
				System.out.println();
				System.out.print("Select the Quantity You want : ");
				int quantity=Integer.parseInt(sc.nextLine());
				amount=(amount+199)*quantity;
			}
			else if(w2==2)
			{
				System.out.println();
				System.out.println();
				System.out.print("Select the Quantity You want : ");
				int quantity=Integer.parseInt(sc.nextLine());
				amount=(amount+299)*quantity;
			}
			else if(w2==3)
			{
				System.out.println();
				System.out.println();
				System.out.print("Select the Quantity You want : ");
				int quantity=Integer.parseInt(sc.nextLine());
				amount=(amount+149)*quantity;
			}
			else if(w2==4)
			{
				System.out.println();
				System.out.println();
				System.out.print("Select the Quantity You want : ");
				int quantity=Integer.parseInt(sc.nextLine());
				amount=(amount+399)*quantity;
			}
			else if(w2==5)
			{
				System.out.println();
				System.out.println();
				System.out.print("Select the Quantity You want : ");
				int quantity=Integer.parseInt(sc.nextLine());
				amount=(amount+299)*quantity;
			}
			else if(w2==6)
			{
				System.out.println();
				System.out.println();
				System.out.print("Select the Quantity You want : ");
				int quantity=Integer.parseInt(sc.nextLine());
				amount=(amount+119)*quantity;
			}
			else if(w2==7)
			{
				System.out.println();
				System.out.println();
				System.out.print("Select the Quantity You want : ");
				int quantity=Integer.parseInt(sc.nextLine());
				amount=(amount+179)*quantity;
			}
			else if(w2==8)
			{
				System.out.println();
				System.out.println();
				System.out.print("Select the Quantity You want : ");
				
				int quantity=Integer.parseInt(sc.nextLine());
				amount=(amount+199)*quantity;
			}
			else if(w2==9)
			{
				System.out.println();
				System.out.println();
				System.out.print("Select the Quantity You want : ");
				
				int quantity=Integer.parseInt(sc.nextLine());
				amount=(amount+149)*quantity;
			}
			else if(w2!=10)
			{
				System.out.println("Invalid enter\nPlease enter valid number");
				Biryani();
			}
	}
        static void vegmeals()
	{
		
		try{
			Thread.sleep(1000);
		}
		catch(InterruptedException e)
		{
		}
		System.out.println();
		System.out.println(yellow+"\t\t\t\t\t\t\t ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^"+reset);
		System.out.println(whitebg+red+"\t\t\t\t\t\t\t\t~~~ SELECT THE RESTRAUNT ~~~"+reset);
		System.out.println(yellow+"\t\t\t\t\t\t\t ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^"+reset);
		System.out.println();
		System.out.println("\t\t\t\t\t\t\t Select 1 for :--> Palleturi-Ruchulu ");
		System.out.println();
		System.out.println("\t\t\t\t\t\t\t Select 2 for :--> Godavari-foods ");
		System.out.println();
		System.out.println("\t\t\t\t\t\t\t Select 3 for :--> Nellore-mess");
		System.out.println();
		System.out.println("\t\t\t\t\t\t\t Select 4 for :--> Babai-Hotel ");
		System.out.println();
		System.out.println("\t\t\t\t\t\t\t Select 5 for :--> Andhra-Bhojanam ");
		System.out.println();
		System.out.print("Enter Your Choise: ");
		int p1=Integer.parseInt(sc.nextLine());
		if(p1==1)
		{
			System.out.println();
			System.out.println(purple+"\t\t\t\t\t\t\t <><><><><><><<><><><><><><><><><><><><><><><><><><><><><><><<<><"+reset);
			System.out.println(cyan+bold+"\t\t\t\t\t\t\t 	 >>>> WELCOME TO PALLETURI-RUCHULU <<<<          "+reset);            
			System.out.println(purple+"\t\t\t\t\t\t\t <><><><><><><<><><><><><><><><><><><><><><><><><><><><><><><<<><"+reset);
			System.out.println();
			m2();
		}
		else if(p1==2)
		{
			System.out.println();
			System.out.println(purple+"\t\t\t\t\t\t\t <><><><><><><<><><><><><><><><><><><><><><><><><><><><><><><<<><"+reset);
			System.out.println(cyan+bold+"\t\t\t\t\t\t\t 	 >>>> WELCOME TO GODAVARI-RUCULU <<<<          "+reset);            
			System.out.println(purple+"\t\t\t\t\t\t\t <><><><><><><<><><><><><><><><><><><><><><><><><><><><><><><<<><"+reset);
			System.out.println();
			m2();
		}
		else if(p1==3)
		{
			System.out.println();
			System.out.println(purple+"\t\t\t\t\t\t\t <><><><><><><<><><><><><><><><><><><><><><><><><><><><><><><<<><"+reset);
			System.out.println(cyan+bold+"\t\t\t\t\t\t\t 	 >>>> WELCOME TO NELLORE-MESS <<<<          "+reset);            
			System.out.println(purple+"\t\t\t\t\t\t\t <><><><><><><<><><><><><><><><><><><><><><><><><><><><><><><<<><"+reset);
			System.out.println();
			m2();
		}
		else if(p1==4)
		{
			System.out.println();
			System.out.println(purple+"\t\t\t\t\t\t\t <><><><><><><<><><><><><><><><><><><><><><><><><><><><><><><<<><"+reset);
			System.out.println(cyan+bold+"\t\t\t\t\t\t\t 	 >>>> WELCOME TO BABAI-HOTEL <<<<          "+reset);            
			System.out.println(purple+"\t\t\t\t\t\t\t <><><><><><><<><><><><><><><><><><><><><><><><><><><><><><><<<><"+reset);
			System.out.println();
			m2();
		}
		else if(p1==5)
		{
			System.out.println();
			System.out.println(purple+"\t\t\t\t\t\t\t <><><><><><><<><><><><><><><><><><><><><><><><><><><><><><><<<><"+reset);
			System.out.println(cyan+bold+"\t\t\t\t\t\t\t 	 >>>> WELCOME TO ANDHRA-BHOJANAM <<<<          "+reset);            
			System.out.println(purple+"\t\t\t\t\t\t\t <><><><><><><<><><><><><><><><><><><><><><><><><><><><><><><<<><"+reset);
			System.out.println();
			m2();
		}
		else
		{
			System.out.println("\t\t\t\t\t\t\t Invalid enter please enter valid");
			 vegmeals();
		}
	}
	static void m2()
	{
		System.out.println();
		System.out.println(red+"\t\t\t\t\t\t\t\t.....HERE IS THE MENU ITEMS........"+reset);
		System.out.println();
		System.out.println("\t\t\t\t\t\t\t ******************* Biryani's ************************");
		System.out.println();
		System.out.println("\t\t\t\t\t\t\t Select 1 for veg-biryani-----------------------------= 100/-");
		System.out.println("\t\t\t\t\t\t\t Select 2 for panner-biryani--------------------------= 299/-");
		System.out.println("\t\t\t\t\t\t\t Select 3 for mushrooms-biryani ----------------------= 149/-");
		System.out.println();
		System.out.println("\t\t\t\t\t\t\t ******************* veg-meals ************************");
		System.out.println();
		System.out.println("\t\t\t\t\t\t\t Select 4 for Veg-Thali--------------------= 399/-");
		System.out.println("\t\t\t\t\t\t\t Select 5 for Sambaar-rice-----------------------= 299/-");
		System.out.println();
		System.out.println("\t\t\t\t\t\t\t ******************** Starters ************************");
		System.out.println();
		System.out.println("\t\t\t\t\t\t\t Select 6 for  Gobi-------------------------------=119/-");
		System.out.println("\t\t\t\t\t\t\t Select 7 for onion-pakoda-----------------------= 299/-");
		System.out.println("\t\t\t\t\t\t\t Select 8 for panner-tikka-----------------------= 179/-");
		System.out.println("\t\t\t\t\t\t\t Select 9 for Baby corn--------------------------= 149/-");
		System.out.println("\t\t\t\t\t\t\t select 10 for Exit");
		System.out.print("Enter Your Choise: ");
		int w2=Integer.parseInt(sc.nextLine());
		if(w2==1)
		{
			System.out.println();
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t Select the Quantity You want : ");
			int quantity=Integer.parseInt(sc.nextLine());
			amount=(amount+100)*quantity;
		}
		else if(w2==2)
		{
			System.out.println();
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t Select the Quantity You want : ");
			int quantity=Integer.parseInt(sc.nextLine());
			amount=(amount+299)*quantity;
		}
		else if(w2==3)
		{
			System.out.println();
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t Select the Quantity You want : ");
			int quantity=Integer.parseInt(sc.nextLine());
			amount=(amount+149)*quantity;
		}
		else if(w2==4)
		{
			System.out.println();
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t Select the Quantity You want : ");
			int quantity=Integer.parseInt(sc.nextLine());
			amount=(amount+399)*quantity;
		}
		else if(w2==5)
		{
			System.out.println();
			System.out.println();
		        System.out.print("\t\t\t\t\t\t\t Select the Quantity You want : ");
			int quantity=Integer.parseInt(sc.nextLine());
			amount=(amount+299)*quantity;
		}
		else if(w2==6)
		{
			System.out.println();
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t Select the Quantity You want : ");
			int quantity=Integer.parseInt(sc.nextLine());
			amount=(amount+119)*quantity;
		}
		else if(w2==7)
		{
			System.out.println();
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t Select the Quantity You want : ");
			int quantity=Integer.parseInt(sc.nextLine());
			amount=(amount+179)*quantity;
		}
		else if(w2==8)
		{
			System.out.println();
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t Select the Quantity You want : ");
			int quantity=Integer.parseInt(sc.nextLine());
			amount=(amount+199)*quantity;
		}
		else if(w2==9)
		{
			System.out.println();
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t Select the Quantity You want : ");
			int quantity=Integer.parseInt(sc.nextLine());
			amount=(amount+149)*quantity;
		}
		else if(w2!=10)
		{
			System.out.println("Invalid enter\nPlease enter valid number");
			vegmeals();
		}
	}
	static void Icecream()
	{
		
		try{
			Thread.sleep(1000);
		}
		catch(InterruptedException e)
		{
		}
		System.out.println();
		System.out.println(yellow+"\t\t\t\t\t\t\t ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^"+reset);
		System.out.println(whitebg+red+"\t\t\t\t\t\t\t\t~~~ SELECT THE RESTRAUNT ~~~"+reset);
		System.out.println(yellow+"\t\t\t\t\t\t\t ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^"+reset);
		System.out.println("     ");
		System.out.println();
		System.out.println("\t\t\t\t\t\t\t Select 1 for :--> Babu-ice creams         ");
		System.out.println();
		System.out.println("\t\t\t\t\t\t\t Select 2 for :--> BPS                   ");
		System.out.println();
		System.out.println("\t\t\t\t\t\t\t Select 3 for :--> kwality walls        ");
		System.out.println();
		System.out.println("\t\t\t\t\t\t\t Select 4 for :--> sangam dairy           ");
		System.out.println();
		System.out.println("\t\t\t\t\t\t\t Select 5 for :--> MAWA BRO                  ");
		System.out.println();     
		System.out.print("Enter Your Choise: ");      
		int p3=Integer.parseInt(sc.nextLine());
		if(p3==1)
		{
			System.out.println();
			System.out.println(purple+"\t\t\t\t\t\t\t <><><><><><><<><><><><><><><><><><><><><><><><><><><><><><><<<><"+reset);
			System.out.println(cyan+bold+"\t\t\t\t\t\t\t 	 >>>> WELCOME TO BABU-ICE CREAMS <<<<          "+reset);            
			System.out.println(purple+"\t\t\t\t\t\t\t <><><><><><><<><><><><><><><><><><><><><><><><><><><><><><><<<><"+reset);
			System.out.println();
			m3();
		}
		else if(p3==2)
		{
			System.out.println();
			System.out.println(purple+"\t\t\t\t\t\t\t <><><><><><><<><><><><><><><><><><><><><><><><><><><><><><><<<><"+reset);
			System.out.println(cyan+bold+"\t\t\t\t\t\t\t 	 >>>> WELCOME TO BPS <<<<          "+reset);            
			System.out.println(purple+"\t\t\t\t\t\t\t <><><><><><><<><><><><><><><><><><><><><><><><><><><><><><><<<><"+reset);
			System.out.println();
			m3();
		}
		else if(p3==3)
		{
			System.out.println();
			System.out.println(purple+"\t\t\t\t\t\t\t <><><><><><><<><><><><><><><><><><><><><><><><><><><><><><><<<><"+reset);
			System.out.println(cyan+bold+"\t\t\t\t\t\t\t 	 >>>> WELCOME TO kwality walls  <<<<          "+reset);            
			System.out.println(purple+"\t\t\t\t\t\t\t <><><><><><><<><><><><><><><><><><><><><><><><><><><><><><><<<><"+reset);
			System.out.println();
			m3();
		}
		else if(p3==4)
		{
			System.out.println();
			System.out.println(purple+"\t\t\t\t\t\t\t <><><><><><><<><><><><><><><><><><><><><><><><><><><><><><><<<><"+reset);
			System.out.println(cyan+bold+"\t\t\t\t\t\t\t 	 >>>> WELCOME TO sangam dairy <<<<          "+reset);            
			System.out.println(purple+"\t\t\t\t\t\t\t <><><><><><><<><><><><><><><><><><><><><><><><><><><><><><><<<><"+reset);
			System.out.println();
			m3();
		}
		else if(p3==5)
		{
			System.out.println();
			System.out.println(purple+"\t\t\t\t\t\t\t <><><><><><><<><><><><><><><><><><><><><><><><><><><><><><><<<><"+reset);
			System.out.println(cyan+bold+"\t\t\t\t\t\t\t 	 >>>> WELCOME TO MAWA BRO <<<<          "+reset);            
			System.out.println(purple+"\t\t\t\t\t\t\t <><><><><><><<><><><><><><><><><><><><><><><><><><><><><><><<<><"+reset);
			System.out.println();
			m3();
		}
		else
		{
			System.out.println("\t\t\t\t\t\t\t Invalid enter please enter valid");
			 Icecream();
		}
	}
	static void m3()
	{
		System.out.println();
		System.out.println(red+"\t\t\t\t\t\t\t\t.....HERE IS THE MENU ITEMS........"+reset);
		System.out.println();
		System.out.println("\t\t\t\t\t\t\t *************** Ice-Creams ****************************");
		System.out.println();
		System.out.println("\t\t\t\t\t\t\t Select 1 for Vennela---------------------------------= 100/-");
		System.out.println("\t\t\t\t\t\t\t Select 2 for Strawberry------------------------------= 99/-");
		System.out.println("\t\t\t\t\t\t\t Select 3 for Butterscotch ---------------------------= 149/-");
		System.out.println("\t\t\t\t\t\t\t Select 4 for pista-----------------------------------= 129/-");
		System.out.println("\t\t\t\t\t\t\t Select 5 for Chocolate-------------------------------= 299/-");
		System.out.println("\t\t\t\t\t\t\t Select 6 for vennela-chocolate------------------------=119/-");
		System.out.println("\t\t\t\t\t\t\t Select 7 for Badam-pista-----------------------------= 299/-");
		System.out.println("\t\t\t\t\t\t\t Select 8 for **Pulla-Ice**-----------------------= 10/-");
		System.out.println("\t\t\t\t\t\t\t Select 9 for kulphi----------------------------------= 49/-");
		System.out.println("\t\t\t\t\t\t\t select 10 for Exit");
		System.out.print("\t\t\t\t\t\t\t Enter Your Choise: ");
		int w2=Integer.parseInt(sc.nextLine());
		if(w2==1)
		{
			System.out.println();
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t Select the Quantity You want : ");
			int quantity=Integer.parseInt(sc.nextLine());
			amount=(amount+100)*quantity;
		}
		else if(w2==2)
		{
			System.out.println();
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t Select the Quantity You want : ");
			int quantity=Integer.parseInt(sc.nextLine());
			amount=(amount+99)*quantity;
		}
		else if(w2==3)
		{
			System.out.println();
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t Select the Quantity You want : ");
			int quantity=Integer.parseInt(sc.nextLine());
			amount=(amount+149)*quantity;
		}
		else if(w2==4)
		{
			System.out.println();
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t Select the Quantity You want : ");
			int quantity=Integer.parseInt(sc.nextLine());
			amount=(amount+129)*quantity;
		}
		else if(w2==5)
		{
			System.out.println();
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t Select the Quantity You want : ");
			int quantity=Integer.parseInt(sc.nextLine());
			amount=(amount+299)*quantity;
		}
		else if(w2==6)
		{
			System.out.println();
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t Select the Quantity You want : ");
			int quantity=Integer.parseInt(sc.nextLine());
			amount=(amount+119)*quantity;
		}
		else if(w2==7)
		{
			System.out.println();
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t Select the Quantity You want : ");
			int quantity=Integer.parseInt(sc.nextLine());
			amount=(amount+179)*quantity;
		}
		else if(w2==8)
		{
			System.out.println();
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t Select the Quantity You want : ");
			int quantity=Integer.parseInt(sc.nextLine());
			amount=(amount+10)*quantity;
		}
		else if(w2==9)
		{
			System.out.println();
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t Select the Quantity You want : ");
			int quantity=Integer.parseInt(sc.nextLine());
			amount=(amount+49)*quantity;
		}
		else if(w2!=10)
		{
			System.out.println("Invalid enter\nPlease enter valid number");
			Icecream();
		}
	}
	static void Tiffins()
	{
		
		try{
			Thread.sleep(1000);
		}
		catch(InterruptedException e)
		{
		}
		System.out.println();
		System.out.println(yellow+"\t\t\t\t\t\t\t ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^"+reset);
		System.out.println(whitebg+red+"\t\t\t\t\t\t\t\t~~~ SELECT THE RESTRAUNT ~~~"+reset);
		System.out.println(yellow+"\t\t\t\t\t\t\t ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^"+reset);
		System.out.println();
		System.out.println("\t\t\t\t\t\t\t Select 1 for :--> Seetharavamma ");
		System.out.println();
		System.out.println("\t\t\t\t\t\t\t Select 2 for :--> Saibu kodi serava ");
		System.out.println();
		System.out.println("\t\t\t\t\t\t\t Select 3 for :--> Aademma ");
		System.out.println();
		System.out.println("\t\t\t\t\t\t\t Select 4 for :--> babai ");
		System.out.println();
		System.out.println("\t\t\t\t\t\t\t Select 5 for :--> tatha");
		System.out.println();
		System.out.print("\t\t\t\t\t\t\t Enter Your Choise: ");
		int p4=Integer.parseInt(sc.nextLine());
		if(p4==1)
		{
			System.out.println("\t\t\t\t\t\t\t welcome to Seetharavamma ");
			m4();
		}
		else if(p4==2)
		{
			System.out.println("\t\t\t\t\t\t\t welcome to Saibu kodi serava ");
			m4();
		}
		else if(p4==3)
		{
			System.out.println("\t\t\t\t\t\t\t welcome to ademma");
			m4();
		}
		else if(p4==4)
		{
			System.out.println("\t\t\t\t\t\t\t welcome to babai");
			m4();
		}
		else if(p4==5)
		{
			System.out.println("\t\t\t\t\t\t\t welcome to tatha ");
			m4();
		}
		else
		{
			System.out.println("\t\t\t\t\t\t\t Invalid enter please enter valid");
			 Tiffins();
		}
	}
	static void m4()
	{
		System.out.println();
		System.out.println(red+"\t\t\t\t\t\t\t\t.....HERE IS THE MENU ITEMS........"+reset);
		System.out.println();
		System.out.println("\t\t\t\t\t\t\t *************** veg-tiffins ****************************");
		System.out.println();
		System.out.println("\t\t\t\t\t\t\t Select 1 for Idly-sambar-----------------------------= 40/-");
		System.out.println("\t\t\t\t\t\t\t Select 2 for Vada-sambar-----------------------------= 49/-");
		System.out.println("\t\t\t\t\t\t\t Select 3 for Bonda ----------------------------------= 30/-");
		System.out.println("\t\t\t\t\t\t\t Select 4 for sada-Dosa-------------------------------= 39/-");
		System.out.println("\t\t\t\t\t\t\t Select 5 for Masala-Dosa-----------------------------= 49/-");
		System.out.println();
		System.out.println("\t\t\t\t\t\t\t *************** Non-veg Tiffins ****************************");
		System.out.println();
		System.out.println("\t\t\t\t\t\t\t Select 6 for  Egg-dosa--------------------------------=59/-");
		System.out.println("\t\t\t\t\t\t\t Select 7 for Paya-Idly-------------------------------= 109/-");
		System.out.println("\t\t\t\t\t\t\t Select 8 for chitti vada-Natu kodi pulusu-----------------------= 129/-");
		System.out.println("\t\t\t\t\t\t\t Select 9 for Tatha-special-Recipe--------------------------= 143/-");
		System.out.println("\t\t\t\t\t\t\t select 10 for Exit");
		System.out.print("\t\t\t\t\t\t\t Enter Your Choise: ");
		int w2=Integer.parseInt(sc.nextLine());
		if(w2==1)
		{
			System.out.println();
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t Select the Quantity You want : ");
			int quantity=Integer.parseInt(sc.nextLine());
			amount=(amount+40)*quantity;
		}
		else if(w2==2)
		{
			System.out.println();
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t Select the Quantity You want : ");
			int quantity=Integer.parseInt(sc.nextLine());
			amount=(amount+49)*quantity;
		}
		else if(w2==3)
		{
			System.out.println();
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t Select the Quantity You want : ");
			int quantity=Integer.parseInt(sc.nextLine());
			amount=(amount+30)*quantity;
		}
		else if(w2==4)
		{
			System.out.println();
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t Select the Quantity You want : ");
			int quantity=Integer.parseInt(sc.nextLine());
			amount=(amount+39)*quantity;
		}
		else if(w2==5)
		{
			System.out.println();
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t Select the Quantity You want : ");
			int quantity=Integer.parseInt(sc.nextLine());
			amount=(amount+49)*quantity;
		}
		else if(w2==6)
		{
			System.out.println();
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t Select the Quantity You want : ");
			int quantity=Integer.parseInt(sc.nextLine());
			amount=(amount+59)*quantity;
		}
		else if(w2==7)
		{
			System.out.println();
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t Select the Quantity You want : ");
			int quantity=Integer.parseInt(sc.nextLine());
			amount=(amount+109)*quantity;
		}
		else if(w2==8)
		{
			System.out.println();
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t Select the Quantity You want : ");
			int quantity=Integer.parseInt(sc.nextLine());
			amount=(amount+129)*quantity;
		}
		else if(w2==9)
		{
			System.out.println();
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t Select the Quantity You want : ");
			int quantity=Integer.parseInt(sc.nextLine());
			amount=(amount+143)*quantity;
		}
		else if(w2!=10)
		{
			System.out.println("Invalid enter\nPlease enter valid number");
			Tiffins();
		}
	}
	static void Sweets()
	{
		
		try{
			Thread.sleep(1000);
		}
		catch(InterruptedException e)
		{
		}
		System.out.println();
		System.out.println(yellow+"\t\t\t\t\t\t\t ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^"+reset);
		System.out.println(whitebg+red+"\t\t\t\t\t\t\t\t~~~ SELECT THE RESTRAUNT ~~~"+reset);
		System.out.println(yellow+"\t\t\t\t\t\t\t ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^"+reset);
		System.out.println();
		System.out.println("\t\t\t\t\t\t\t Select 1 for :--> pullaiah ");
		System.out.println();
		System.out.println("\t\t\t\t\t\t\t Select 2 for :--> murali krishna ");
		System.out.println();
		System.out.println("\t\t\t\t\t\t\t Select 3 for :--> radha krishna ");
		System.out.println();
		System.out.println("\t\t\t\t\t\t\t Select 4 for :--> saibu sweets ");
		System.out.println();
		System.out.println("\t\t\t\t\t\t\t Select 5 for :--> nanda sweets ");
		System.out.println();
		System.out.print("\t\t\t\t\t\t\t Enter Your Choise: ");
		int p5=Integer.parseInt(sc.nextLine());
		if(p5==1)
		{
			System.out.println("\t\t\t\t\t\t\t welcome to pullaiah");
			m5();
		}
		else if(p5==2)
		{
			System.out.println("\t\t\t\t\t\t\t welcome to murali krishna");
			m5();
		}
		else if(p5==3)
		{
			System.out.println("\t\t\t\t\t\t\t welcome to radha krishna");
			m5();
		}
		else if(p5==4)
		{
			System.out.println("\t\t\t\t\t\t\t welcome to saibu sweets");
			m5();
		}
		else if(p5==5)
		{
			System.out.println("\t\t\t\t\t\t\t welcome to nanda sweets");
			m5();
		}
		else
		{
			System.out.println("\t\t\t\t\t\t\t Invalid enter please enter valid");
			 Biryani();
		}
	}
	static void m5()
	{
		System.out.println();
		System.out.println(red+"\t\t\t\t\t\t\t\t.....HERE IS THE MENU ITEMS........"+reset);
		System.out.println();
		System.out.println("*************** Rand Noru Teepi chesukuni pondi ****************************");
		System.out.println();
		System.out.println("\t\t\t\t\t\t\t Select 1 for Laddu---------------------------------------= 40/-");
		System.out.println("\t\t\t\t\t\t\t Select 2 for Badusha-------------------------------------= 49/-");
		System.out.println("\t\t\t\t\t\t\t Select 3 for Rasagulla ----------------------------------= 30/-");
		System.out.println("\t\t\t\t\t\t\t Select 4 for Bread-Halwa-----------------------------------= 39/-");
		System.out.println("\t\t\t\t\t\t\t Select 5 for Malykaja------------------------------------= 49/-");
		System.out.println("\t\t\t\t\t\t\t Select 6 for Zangri---------------------------------------=59/-");
		System.out.println("\t\t\t\t\t\t\t Select 7 for Rasmali------------------------------------= 109/-");
		System.out.println("\t\t\t\t\t\t\t Select 8 for pootha-rekulu------------------------------= 129/-");
		System.out.println("\t\t\t\t\t\t\t Select 9 for Today's Special GULAB-JAM--------------------------------= 43/-");
		System.out.println("\t\t\t\t\t\t\t select 10 for Exit");
		System.out.print("\t\t\t\t\t\t\t Enter Your Choise: ");
		int w2=Integer.parseInt(sc.nextLine());
		if(w2==1)
		{
			System.out.println();
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t Select the Quantity You want : ");
			int quantity=Integer.parseInt(sc.nextLine());
			amount=(amount+40)*quantity;
		}
		else if(w2==2)
		{
			System.out.println();
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t Select the Quantity You want : ");
			int quantity=Integer.parseInt(sc.nextLine());
			amount=(amount+49)*quantity;
		}
		else if(w2==3)
		{
			System.out.println();
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t Select the Quantity You want : ");
			int quantity=Integer.parseInt(sc.nextLine());
			amount=(amount+30)*quantity;
		}
		else if(w2==4)
		{
			System.out.println();
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t Select the Quantity You want : ");
			int quantity=Integer.parseInt(sc.nextLine());
			amount=(amount+39)*quantity;
		}
		else if(w2==5)
		{
			System.out.println();
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t Select the Quantity You want : ");
			int quantity=Integer.parseInt(sc.nextLine());
			amount=(amount+49)*quantity;
		}
		else if(w2==6)
		{
			System.out.println();
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t Select the Quantity You want : ");
			int quantity=Integer.parseInt(sc.nextLine());
			amount=(amount+59)*quantity;
		}
		else if(w2==7)
		{
			System.out.println();
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t Select the Quantity You want : ");
			int quantity=Integer.parseInt(sc.nextLine());
			amount=(amount+109)*quantity;
		}
		else if(w2==8)
		{
			System.out.println();
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t Select the Quantity You want : ");
			int quantity=Integer.parseInt(sc.nextLine());
			amount=(amount+129)*quantity;
		}
		else if(w2==9)
		{
			System.out.println();
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t Select the Quantity You want : ");
			int quantity=Integer.parseInt(sc.nextLine());
			amount=(amount+43)*quantity;
		}
		else if(w2!=10)
		{
			System.out.println("Invalid enter\nPlease enter valid number");
			Sweets();
		}
	}
	static void CVSPECIAL()
	{
		System.out.println();
		System.out.println();
		System.out.println();
		System.out.println(purple+ital+blink+"\t\t\t\t\t\t\t\t   Welcome to CV-SPECIALS");
		System.out.println();
		System.out.println();
		System.out.println(green+"\t\t\t\t\t\t******************** EAT WELL && TRAVEL AFTEN ***********************"+reset);
		System.out.println();
		System.out.println(yellow+"\t\t\t\t\t\t   *********************** VEG-COMBO ****************************"+reset);
		System.out.println();
		System.out.println(red+"\t\t\t\t\t\t\t\tCOMBO-CONTAINS-- Three types of rices");
		System.out.println();
		System.out.println(blue+"\t\t\t\t\t\t\t\t     12 types of curries and fries\n\t\t\t\t\t\t\t\t            Ice-cream\n\t\t\t\t\t\t\t\t              Sweet");
		System.out.println();
		System.out.println(redbri+"\t\t\t\t\t\t\t Select 1 for 2 persons-combo-------------------------------= 199/-");
		System.out.println("\t\t\t\t\t\t\t Select 2 for 4 persons-combo ------------------------------= 300/-");
		System.out.println("\t\t\t\t\t\t\t Select 3 for 6 persons-combo-------------------------------= 555/-"+reset);
		System.out.println();
		System.out.println(yellow+"\t\t\t\t\t\t   *************************** NON-VEG COMBO ********************"+reset);
		System.out.println();
		System.out.println(red+"\t\t\t\t\t\t\t\t\tCOMBO CONTAINS");
		System.out.println();
		System.out.println(blue+"\t\t\t\t\t\t\t\t         Mixed Birayani\n\t\t\t\t\t\t\t\t         Chicken-Lollipops\n\t\t\t\t\t\t\t\t         One-Ice Cream\n\t\t\t\t\t\t\t\t         One-Sweet\n\t\t\t\t\t\t\t\t         Cool Drink");
		System.out.println();
		System.out.println(cyan+"\t\t\t\t\t\t\t Select 4 for 2 presons-combo-----------------------= 299/-");
		System.out.println("\t\t\t\t\t\t\t Select 5 for 4 persons-combo-----------------------= 499/-");
		System.out.println("\t\t\t\t\t\t\t Select 6 for 6 persons-combo-----------------------= 699/-");
		System.out.println("\t\t\t\t\t\t\t select 7 for Exit"+reset);
		System.out.println();
		System.out.print("\t\t\t\t\t\t\t Enter Your Choise: ");
		int w2=Integer.parseInt(sc.nextLine());
		if(w2==1)
		{
			System.out.println();
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t Select the Quantity You want : ");
			int quantity=Integer.parseInt(sc.nextLine());
			amount=(amount+199)*quantity;
		}
		else if(w2==2)
		{
			System.out.println();
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t Select the Quantity You want : ");
			int quantity=Integer.parseInt(sc.nextLine());
			amount=(amount+300)*quantity;
		}
		else if(w2==3)
		{
			System.out.println();
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t Select the Quantity You want : ");
			int quantity=Integer.parseInt(sc.nextLine());
			amount=(amount+555)*quantity;
		}
		else if(w2==4)
		{
			System.out.println();
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t Select the Quantity You want : ");
			int quantity=Integer.parseInt(sc.nextLine());
			amount=(amount+299)*quantity;
		}
		else if(w2==5)
		{
			System.out.println();
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t Select the Quantity You want : ");
			int quantity=Integer.parseInt(sc.nextLine());
			amount=(amount+499)*quantity;
		}
		else if(w2==6)
		{
			System.out.println();
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t Select the Quantity You want : ");
			int quantity=Integer.parseInt(sc.nextLine());
			amount=(amount+699)*quantity;
		}
		
		else if(w2!=7)
		{
			System.out.println("Invalid enter\nPlease enter valid number");
			CVSPECIAL();
		}
	}
	static void SWARGALOKAM()
	{
	System.out.println(whitebg+red+bold+blink+"\t\t\t\t\t\t\t  >>>>>>>>>>>>>> SWARGA LOKANIKI SWAGATHAM <<<<<<<<<<<<<"+reset);
	System.out.println();
	try{
			Thread.sleep(2000);
			}
			catch(InterruptedException e)
			{
			}
	System.out.println(green+bold+"\t\t\t\t\t\t                               ,|");
        System.out.println("\t\t\t\t\t\t                             //|                              ,|");
        System.out.println("\t\t\t\t\t\t                           //,/                             -~ |");
        System.out.println("\t\t\t\t\t\t                         // / |                         _-~   /  ,");
        System.out.println("\t\t\t\t\t\t                       /'/ / /                       _-~   _/_-~ |");
        System.out.println("\t\t\t\t\t\t                      ( ( / /'                   _ -~     _-~ ,/'");
        System.out.println("\t\t\t\t\t\t                       \\~\\/\\'/|             __--~~__--\\ _-~  _/,");
        System.out.println("\t\t\t\t\t\t               ,,)))))));, \\/~-_     __--~~  --~~  __/~  _-~ /");
        System.out.println("\t\t\t\t\t\t            __))))))))))))));,>/\\   /        __--~~  \\-~~ _-~");
        System.out.println("\t\t\t\t\t\t           -\\(((((''''(((((((( >~\\/     --~~   __--~' _-~ ~|");
        System.out.println("\t\t\t\t\t\t  --==//////((''  .     `)))))), /     ___---~~  ~~\\~~__--~");
        System.out.println("\t\t\t\t\t\t          ))| @    ;-.     (((((/           __--~~~'~~/");
        System.out.println("\t\t\t\t\t\t          ( `|    /  )      )))/      ~~~~~__\\__---~~__--~~--_");
        System.out.println("\t\t\t\t\t\t             |   |   |       (/      ---~~~/__-----~~  ,;::'  \\         ,");
        System.out.println("\t\t\t\t\t\t             o_);   ;        /      ----~~/           \\,-~~~\\  |       /|");
        System.out.println("\t\t\t\t\t\t                   ;        (      ---~~/         `:::|      |;|      < >");
        System.out.println("\t\t\t\t\t\t                  |   _      `----~~~~'      /      `:|       \\;_____//");
        System.out.println("\t\t\t\t\t\t            ______/\\/~    |                 /        /         ~------~");
        System.out.println("\t\t\t\t\t\t          /~;;.____/;;'  /          ___----(   `;;;/");
        System.out.println("\t\t\t\t\t\t         / //  _;______;'------~~~~~    |;;/\\    /");
        System.out.println("\t\t\t\t\t\t        //  | |                        /  |  \\;;,\\");
        System.out.println("\t\t\t\t\t\t       (<_  | ;                      /',/-----'  _>");
        System.out.println("\t\t\t\t\t\t        \\_| ||_                     //~;~~~~~~~~~");
        System.out.println("\t\t\t\t\t\t            `\\_|                   (,~~");
        System.out.println("\t\t\t\t\t\t                                    \\~\\");
        System.out.println("\t\t\t\t\t\t                                     ~~"+reset);
	System.out.println();
	System.out.println();
			try{
			Thread.sleep(5000);
			}
			catch(InterruptedException e)
			{
			}
	
	System.out.println("                                                                                         ");
        System.out.println("                                                                                         ");
        System.out.println(yellow+bold+blink+"\t\t\t\t\t     BBBBBBBBBBBBBBBBB                       AAA                    RRRRRRRRRRRRRRRRR   ");
        System.out.println("\t\t\t\t\t     B::::::::::::::::B                     A:::A                   R::::::::::::::::R  ");
        System.out.println("\t\t\t\t\t     B::::::BBBBBB:::::B                   A:::::A                  R::::::RRRRRR:::::R ");
        System.out.println("\t\t\t\t\t     BB:::::B     B:::::B                 A:::::::A                 RR:::::R     R:::::R"+reset);
        System.out.println(cyan+bold+blink+"\t\t\t\t\t      B::::B     B:::::B                 A:::::::::A                  R::::R     R:::::R");
        System.out.println("\t\t\t\t\t       B::::B     B:::::B               A:::::A:::::A                 R::::R     R:::::R");
        System.out.println("\t\t\t\t\t       B::::BBBBBB:::::B               A:::::A A:::::A                R::::RRRRRR:::::R ");
        System.out.println("\t\t\t\t\t       B:::::::::::::BB               A:::::A   A:::::A               R:::::::::::::RR  "+reset);
        System.out.println(red+bold+blink+"\t\t\t\t\t       B::::BBBBBB:::::B             A:::::A     A:::::A              R::::RRRRRR:::::R ");
        System.out.println("\t\t\t\t\t       B::::B     B:::::B           A:::::AAAAAAAAA:::::A             R::::R     R:::::R");
        System.out.println("\t\t\t\t\t       B::::B     B:::::B          A:::::::::::::::::::::A            R::::R     R:::::R");
        System.out.println("\t\t\t\t\t       B::::B     B:::::B         A:::::AAAAAAAAAAAAA:::::A           R::::R     R:::::R"+reset);
        System.out.println(purple+blink+bold+"\t\t\t\t\t     BB:::::BBBBBB::::::B        A:::::A             A:::::A        RR:::::R     R:::::R");
        System.out.println("\t\t\t\t\t     B:::::::::::::::::B        A:::::A               A:::::A       R::::::R     R:::::R");
        System.out.println("\t\t\t\t\t     B::::::::::::::::B        A:::::A                 A:::::A      R::::::R     R:::::R");
        System.out.println("\t\t\t\t\t     BBBBBBBBBBBBBBBBB        AAAAAAA                   AAAAAAA     RRRRRRRR     RRRRRRR"+reset);
	
        System.out.println("                                                                                         ");
        System.out.println("                                                                                         ");
        System.out.println("                                                                                         ");
	try{
			Thread.sleep(5000);
			}
			catch(InterruptedException e)
			{
			}
        System.out.println(green+"\t\t\t\t\t\t\t            BAR RULES......                                                                       ");
        System.out.println("                                                                                         ");
        System.out.println("\t\t\t\t\t\t\t                         IF YOU ARE STILL STANDING...                                                     ");
	System.out.println("                                                                                         ");
        System.out.println("\t\t\t\t\t\t\t                                              ...YOU NEED ANOTHER PEG !                    "+reset);
			try{
			Thread.sleep(3000);
			}
			catch(InterruptedException e)
			{
			}
	System.out.println();
	System.out.println();
		System.out.println("\t\t\t\t\t\t\t SELECT THE DRINK YOU WANT ");
		System.out.println();
		System.out.println(yellowbg+blue+bold+blink+"\t\t\t\t\t\t ************************* BEERS ********************************"+reset);
		System.out.println();
		System.out.println();
		System.out.println(red+"\t\t\t\t\t\t Select 1 for TUBORG GOLD PREMIUM STRONG BEER-------------------------------= 199/-"+reset);
		System.out.println();
		System.out.println(red+"\t\t\t\t\t\t Select 2 for 4 KING FISHER PREMIUM LARGE BEER ------------------------------= 250/-"+reset);
		System.out.println();
		System.out.println(red+"\t\t\t\t\t\t Select 3 for 6 BHOM..BHOM --------------------------------------------------= 200/-"+reset);
		System.out.println();
		System.out.println(yellowbg+blue+bold+blink+"\t\t\t\t\t\t ************************* WHISKY'S ******************************"+reset);
		System.out.println();
		System.out.println();
		System.out.println(red+"\t\t\t\t\t\t Select 4 8 PM PREMIUM BLACK EXQUISITE WHISKY(750ML)-------------------- -----= 425/-"+reset);
		System.out.println();
		System.out.println(red+"\t\t\t\t\t\t Select 5 for 100 PIPERS DELUXE BLENDED SCOTCH WHISKY(375ML)------------------= 595/-"+reset);
		System.out.println();
		System.out.println();
		System.out.println(yellowbg+blue+bold+blink+"\t\t\t\t\t\t ******************** FOR-MASS CANDIDATES *************************"+reset);
		System.out.println();
		System.out.println();
		System.out.println(red+"\t\t\t\t\t\t Select 6 for MANSHION HOUSE(FULL)-----------------------= 690/-"+reset);
		System.out.println();
		System.out.println(red+"\t\t\t\t\t\t Select 7 for SPECIAL STATUS-----------------------------= 150/-"+reset);
		System.out.println();
		System.out.println(red+"\t\t\t\t\t\t Select 8 for PRESIDENT MEDAL----------------------------= 180/-"+reset);
		System.out.println();
		System.out.println(red+"\t\t\t\t\t\t select 9 for Exit"+reset);
		System.out.println();
		System.out.println(purple+"\t\t\t\t\t\t <><><><><><><<><><><><><><><><><><><><><><><><><><><><><><><<<><"+reset);
		System.out.println(cyan+bold+blink+"\t\t\t\t\t\t 	 >>>> DRINKING ALCOHOL IS INJURIOUS TO HEALTH <<<<          "+reset);            
		System.out.println(purple+"\t\t\t\t\t\t <><><><><><><<><><><><><><><><><><><><><><><><><><><><><><><<<><"+reset);
		System.out.println();
		System.out.print("\t\t\t\t\t\t\t Enter Your Choise: ");
		int w2=Integer.parseInt(sc.nextLine());
		if(w2==1)
		{
			//System.out.println();
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t Select the Quantity You want : ");
			int quantity=Integer.parseInt(sc.nextLine());
			amount=(amount+199)*quantity;
		}
		else if(w2==2)
		{
			//System.out.println();
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t Select the Quantity You want : ");
			int quantity=Integer.parseInt(sc.nextLine());
			amount=(amount+250)*quantity;
		}
		else if(w2==3)
		{
			System.out.println();
			//System.out.println();
			System.out.print("\t\t\t\t\t\t\t Select the Quantity You want : ");
			int quantity=Integer.parseInt(sc.nextLine());
			amount=(amount+200)*quantity;
		}
		else if(w2==4)
		{
			//System.out.println();
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t Select the Quantity You want : ");
			int quantity=Integer.parseInt(sc.nextLine());
			amount=(amount+425)*quantity;
		}
		else if(w2==5)
		{
			//System.out.println();
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t Select the Quantity You want : ");
			int quantity=Integer.parseInt(sc.nextLine());
			amount=(amount+595)*quantity;
		}
		else if(w2==6)
		{
			//System.out.println();
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t Select the Quantity You want : ");
			int quantity=Integer.parseInt(sc.nextLine());
			amount=(amount+690)*quantity;
		}
		else if(w2==7)
		{
			//System.out.println();
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t Select the Quantity You want : ");
			int quantity=Integer.parseInt(sc.nextLine());
			amount=(amount+150)*quantity;
		}
		else if(w2==8)
		{
			//System.out.println();
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t Select the Quantity You want : ");
			int quantity=Integer.parseInt(sc.nextLine());
			amount=(amount+180)*quantity;
		}
		else if(w2!=9)
		{
			System.out.println("\t\t\t\t\t\t\t Invalid enter\nPlease enter valid number");
			SWARGALOKAM();
		}
	}
}


//import java.util.*;
class Tickets extends game
{
	static String reset="\u001B[0m";
	static String bold="\u001B[1m";
	static String blink="\u001B[5m";
	static String red="\u001B[31m";
	static String green="\u001B[32m";
	static String yellow="\u001B[33m";
	static String blue="\u001B[34m";
	static String purple="\u001B[35m";
	static String cyan="\u001B[36m";
	static String white="\u001B[37m";
	static String whitebg="\u001B[47m";
	static String cyanbg="\u001B[46m";
	//static String whitebg="\u001B[47m";
	static String back ="\u001B[30m";
	static String yellowbg="\u001B[43m";
	static final String redbri = "\033[1;91m";
	
	static String bgreen="\u001B[42m";
	static String byellow="\u001B[43m";
	static String bblue="\u001B[44m";
	static String bpurple="\u001B[45m";
	static String bcyan="\u001B[46m";
	static String change="\u001B[7m";
	static String thick="\u001B[1m";

	static int a1=1;
	static Scanner sc=new Scanner(System.in);
	static int amount=0;
	static int dis=0;
	public static void main(String[]args)
	{
		Tickets obj=new Tickets();
		System.out.println();                                               
		System.out.println(blue+blink+whitebg+"     \t \t \t \t \t \t \t   |   WELCOME  TO TRAVEL ANY WHERE  |      \t \t \t \t \t \t        "+reset);
		System.out.println();                                               
		TicketSelection();
		billing();
	}
	static void billing()
	{
		if(amount==0)
		{
			System.out.println(red+blink+"       \t \t \t \t \t \t \t   |   THANK YOU VISIT AGAIN  |      \t \t \t \t \t \t  \t         "+reset);
		}
		else
		{
			//System.out.println(det);
			if(dis!=0 && w!=0)
			{
				System.out.println();
				System.out.println(white+"\t\t\t\t\t\t\t\t-----------------------------------------------");
				System.out.println("\t\t\t\t\t\t\t\t| Amount                        = "+amount+"        |");
				int x3=(amount*20/100);
				int x4=(amount-x3);
				int x2=(amount*15/100);
				//System.out.println((x1+x2+30));
				System.out.println("\t\t\t\t\t\t\t\t| Discount Prize                = -"+(amount-x4)+"/-      |");
				System.out.println("\t\t\t\t\t\t\t\t| Discount Prize(on gaming)     = -"+(amount-x4)+"/-      |");
				System.out.println("\t\t\t\t\t\t\t\t| GST Amount                    = "+(x2)+"/-       |");
				//System.out.println("\t\t\t\t\t\t\t\t| Delivery Charges              = 30          |");
				//System.out.println();
				System.out.println(white+"\t\t\t\t\t\t\t\t-----------------------------------------------");
				System.out.println(cyan+"\t\t\t\t\t\t\t\tTotal Amount                = "+((amount+x2)-(amount-x4))+"/-");
				System.out.println();
			}
			else if(dis!=0)
			{
				System.out.println();
				System.out.println(white+"\t\t\t\t\t\t\t\t------------------------------------");
				System.out.println("\t\t\t\t\t\t\t\t| Amount             = "+amount+"        |");
				int x3=(amount*20/100);
				int x4=(amount-x3);
				int x2=(amount*15/100);
				//System.out.println((x1+x2+30));
				System.out.println("\t\t\t\t\t\t\t\t| Discount Prize     = -"+(amount-x4)+"/-      |");
				System.out.println("\t\t\t\t\t\t\t\t| GST Amount         = "+(x2)+"/-       |");
				//System.out.println("\t\t\t\t\t\t\t\t| Delivery Charges   = 30          |");
				//System.out.println();
				System.out.println(white+"\t\t\t\t\t\t\t\t------------------------------------");
				System.out.println(cyan+"\t\t\t\t\t\t\t\tTotal Amount     = "+((amount+x2)-(amount-x4))+"/-");
				System.out.println();
			}
			else
			{
				System.out.println();
				System.out.println(white+"\t\t\t\t\t\t\t\t------------------------------------");
				System.out.println("\t\t\t\t\t\t\t\t| Amount             = "+amount+"        |");
				int x2=(amount*20/100);
				System.out.println("\t\t\t\t\t\t\t\t| GST Amount        = "+(x2)+"/-        |");
				System.out.println("\t\t\t\t\t\t\t\t|                                  | ");
				System.out.println(white+"\t\t\t\t\t\t\t\t------------------------------------");
				System.out.println(cyan+"\t\t\t\t\t\t\t\t Total Amount       = "+(amount+x2+30)+"/-");
			}
			System.out.println();
			System.out.println("\t\t\t\t\t\t\t\t\tSelect Your Payment Method");
			System.out.println();
			System.out.println(redbri+"\t\t\t\t\t\t             1. PhonePe          2.Google pay          3.Paytm          ");
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t\t\tEnter Choise: ");
			int a3=sc.nextInt();
			System.out.println();
			System.out.print(yellow+"\t\t\t\t\t\t\t\t\tEnter PIN Number: ");
			int a1=sc.nextInt();
			try{
			Thread.sleep(1000);
			}
			catch(InterruptedException e)
			{
			}
			System.out.println();
			System.out.println();
			System.out.println(green+"\t\t\t\t\t\t\t\t\tTransaction Successful");
			System.out.println();
			System.out.println();
			
			System.out.println(red+blink+"     \t \t \t \t \t \t \t     |   THANK YOU VISIT AGAIN  |      \t \t \t \t \t \t \t          "+reset);
		}
	}
	static void TicketSelection()
	{
		System.out.println();
		System.out.println();
		System.out.println(yellow+"\t\t\t\t\t\t\t  Select 1 for Online Train Ticket Booking");
		System.out.println(redbri+"\t\t\t\t\t\t\t  Select 2 for Online Movie Ticket Booking");
		System.out.println(cyan+"\t\t\t\t\t\t\t  Select 3 for Online Bus Ticket Booking");
		System.out.println(green+"\t\t\t\t\t\t\t  Select any key to exit"+reset); 
		System.out.println();  
		int x1=Integer.parseInt(sc.nextLine());
		if(x1==1)
		{
			Train_Ticket_Booking();
			bookMore();
		}
		else if(x1==2)
		{
			Movie_Ticket_Booking();
			bookMore();
		}
		else if(x1==3)
		{
			Bus_Ticket_Booking();
			bookMore();
		}
	}
	static void bookMore()
	{ 
		System.out.println();
		System.out.print(cyan+"\t\t\t\t\t\t\t  Do You want to Book More.....> Select 1 \n\t\t\t\t\t\t\t  Or else.....> Select 2: "+reset);
			boolean c1=true;
			while(c1)
			{
				int xx1=Integer.parseInt(sc.nextLine());
				if(xx1==1)
				{
					TicketSelection();
					break;
				}
				else
				{
					c1=false;
				}
			}
	}
	static void Train_Ticket_Booking()
	{
		System.out.printf("%135s%n",whitebg+purple+"                     Welcome to Online Train Ticket Booking                     "+reset);
		System.out.println();
		System.out.printf("%110s%n",green+"Indian Railway Ticket Reservation........>Select 1");
		System.out.println();
		System.out.printf("%110s%n","Book Tatkal Train Tickets Online ........>Select 2"+reset);
		System.out.println();
		int x2=Integer.parseInt(sc.nextLine());
		if(x2==1)
		{
			Reservation();
		}
		else if(x2==2)
		{
			Tatkal();
		}
		else
		{
			System.out.println();
			System.out.printf("%90s%n",blue+"Invalid User Input \nplease provide valid Input"+reset);
			Train_Ticket_Booking();
		}
	}
	static void Reservation()
	{
		System.out.println();
		System.out.printf("%110s%n",whitebg+green+"Select Your Starting Location"+reset);
		System.out.println();
		System.out.printf("%90s%n",red+"                                                                          1)Hyderbad \n                                                                          2)Bangalore \n                                                                          3)Chennai \n                                                                          4)Tirupathi"+reset); 
		System.out.println();
		int x3=Integer.parseInt(sc.nextLine());
		if(x3==1 || x3==2 || x3==3 || x3==4)
		{
			System.out.println();
			System.out.printf("%110s%n",whitebg+green+"Select Your Destination here"+reset);
			System.out.println();
			System.out.printf("%120s%n",red+"                                                                          1)Ooty \n                                                                          2)Delhi \n                                                                          3)Coorg \n                                                                          4)Vizag \n                                                                          5)Pakistan"+reset);
			System.out.println();
			while(true)
			{
			int x4=Integer.parseInt(sc.nextLine());
				if(x4==1 || x4==2 || x4==3 || x4==4 || x4==5)
				{
					ClassToTravel();
					break;
				}
				else
				{
					System.out.println();
					System.out.printf("%90s%n",blue+"Invalid User Input \nplease provide valid Input"+reset);
				}
			}
		}
		else
		{
			System.out.println();
			System.out.printf("%90s%n",blue+"Invalid User Input \nplease provide valid Input"+reset);
			Reservation();
		}
	}
	static void Tatkal()
	{
		 Reservation();
	}
	static String det="";	
	static void ClassToTravel()
	{
		acbus();
	}

	static void MovieNames()
	{
		System.out.println();
		System.out.println(redbri+"\t\t\t\t\t\t\t\tSelect Movie Name");
		System.out.println();
		System.out.printf("%90s%n",purple+"                                                                     1)Bro \n                                                                     2)RRR \n                                                                     3)Samajavaragamana \n                                                                     4)Baby "+reset);
		int x10=Integer.parseInt(sc.nextLine());
		if(x10==1 || x10==2 || x10==3 || x10==4)
		{
			System.out.println();
			System.out.printf("%102s%n",whitebg+purple+"Enter No of Tickets: "+reset);
			int x11=Integer.parseInt(sc.nextLine());
			System.out.println();
			System.out.printf("%90s%n",cyan+"                                                                 1)Balcony Seat 300/- \n                                                                Any key for Family Circle 250/-"+reset);
			System.out.println();
			System.out.printf("%90s%n",green+"Select One: "+reset);
			int x12=Integer.parseInt(sc.nextLine());
			if(x12==1)
				amount=amount+(300*x12);
			else
				amount=amount+(250*x12);
		}
			
	}
	static void Movie_Ticket_Booking()
	{
		System.out.println();
		System.out.println(byellow+purple+"\t\t\t\t\t\t\t  Welcome to Online Movie Ticket Booking"+reset);
		System.out.println();
		System.out.println(redbri+"\t\t\t\t\t\t\t\tSelect Which Show You Have to Watch"+reset);
		System.out.println();
		System.out.printf("%90s%n",blue+"                                                                     1)Morning Show \n                                                                     2)Matinee \n                                                                     3)1st Show \n                                                                     4)2nd Show"+reset);
		int x9=Integer.parseInt(sc.nextLine());
		if(x9==1 || x9==2 || x9==3 || x9==4 )
		{
			MovieNames();
		}
	}
	static void Bus_Ticket_Booking()
	{
		System.out.println();
		System.out.printf("%110s%n",whitebg+red+"Welcome to Online Bus Ticket Booking"+reset);
		System.out.println();
		System.out.println(cyan+blink+"\t\t\t\t\t\t\t\tTest Your Luck here"+reset);
		System.out.println();
		System.out.printf("%120s%n",green+"Enter Number From 1 to 5 If Number Matches You will get Discount of 20%"+reset);
		System.out.println();
		System.out.print("\t\t\t\t\t\t\t\tEnter Your Number: ");
		int x15=2;
		int x16=Integer.parseInt(sc.nextLine());
		if(x15==x16)
		{
			dis++;
			System.out.println();
			System.out.printf("%120s%n",blue+blink+"Congratulations.........! 20% Discount applied on Your Ticket Booking"+reset);
		}
		else
		{
			System.out.println();
			System.out.printf("%90s%n",blue+"Sorry You Didn't get any Discount Better luck next time"+reset);
		}
		bus();
	}
	static void bus()
	{
		System.out.println();
		System.out.printf("%108s%n",whitebg+blue+"Select Your Starting Location"+reset);
		System.out.println();
		System.out.printf("%90s%n",purple+"                                                                       1)Hyderbad \n                                                                       2)Bangalore \n                                                                       3)Chennai \n                                                                       4)Tirupathi"+reset);
		int x17=Integer.parseInt(sc.nextLine());
		if(x17==1 || x17==2 || x17==3 || x17==4)
		{
			System.out.println();
			System.out.printf("%108s%n",whitebg+green+"Select Your Destination here"+reset);
			System.out.println();
			System.out.printf("%90s%n",cyan+"                                                                        1)Bangalore \n                                                                        2)Kadapa \n                                                                        3)Coorg \n                                                                        4)Hyderabad \n                                                                        5)Tirupathi"+reset);
			int x18=Integer.parseInt(sc.nextLine());
			if(x18==1 || x18==2 || x18==3 || x18==4 || x18==5)
			{
				System.out.println();
				System.out.println(green+"\t\t\t\t\t\t\t\t\tSelect 1 .....> A/c");System.out.println("\t\t\t\t\t\t\t\t\tSelect 2 .....> Non A/c"+reset);
				int x19=Integer.parseInt(sc.nextLine());
				if(x19==1)
				{
					acbus();
				}
				else
				{
					nonac();
				}
			}
		}
		else
		{
			System.out.println();
			System.out.printf("%100s%n",blue+"Invalid User Input \nplease provide valid Input"+reset);
			bus();
		}
	}
	static void acbus()
	{
		System.out.println();
		System.out.print(yellow+"\t\t\t\t\t\t\t\tPlease Enter Number of Tickets To Book: "+reset);
		int x19=Integer.parseInt(sc.nextLine());
		for(int i=a1;i<=x19;i++)
		{
			det=det+"passenger "+i+" details\n";
		        System.out.println();
			System.out.print(purple+"\t\t\t\t\t\t\t\tEnter Passenger"+i+" Name       : ");
			String x6=sc.nextLine();
			det=det+"Name "+x6+"\n";
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t\tEnter Passenger"+i+" Age        : ");
			int x7=Integer.parseInt(sc.nextLine());
			det=det+"Age "+x7+"\n";
			System.out.println();
			System.out.print("\t\t\t\t\t\t\t\tEnter Passenger"+i+" Gender(M/F): ");
			while(true)
			{
				String x8=sc.nextLine();
				if(x8.equals("m") || x8.equals("f") || x8.equals("M") || x8.equals("F")) 
				{
					det=det+"Gender "+x8+"\n";
					break;
				}
				else
				{
					System.out.println();
					System.out.print(blue+"\t\t\t\t\t\t\t\tInvalid Input...Provide Valid One(M/F): ");
				}
			}
		}
		System.out.println();
		System.out.println(yellow+"\t\t\t\t\t\t\t\tSelect 1.....> for Seater (1000/-)");
		System.out.println("\t\t\t\t\t\t\t\tSelect 2.....> for Sleeper (1500/-)"+reset);
		while(true)
		{
			int x21=Integer.parseInt(sc.nextLine());
			if(x21==1 && dis==1)	
			{
				int discount=(20/100*1000)*x19;
				amount=(amount+800)*x19-discount;
				break;
			}
			else if(x21==1 && dis==0)
			{ 
				amount=(amount+1000)*x19;
				break;
			}
			else if(x21==2 && dis==1)
			{
				int discount=(20/100*1500)*x19;
				amount=(amount+800)*x19-discount;
				break;
			}
			else if(x21==2 && dis==0)
			{
				amount=(amount+1500)*x19;
				break;
			}
			else
			{
				System.out.println();
				System.out.printf("%100s%n",blue+"Invalid User Input \nplease provide valid Input"+reset);
			}
		}
	}
	static void nonac()
	{
		acbus();	
	}
}
