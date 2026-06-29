# Java Practice Programs (All 50 Programs)

> **Source:** Pages 176–202 of the Java Notes PDF  
> All programs use `Scanner` class for user input. Add `import java.util.Scanner;` at the top of each program.

---

## Program 1: Check if Number is Odd or Even

```java
class Oddeven
{
public static void main(String[]args)
{
int n ;
Scanner sc = new Scanner(System.in);
System.out.println("Enter the number : ");
n = sc.nextInt();
if(n%2==0)
{
System.out.println("It is an even number : " +n);
}
else
{
System.out.println("It is an odd number : " +n);
}
}
}
```

---

## Program 2: Factorial of a Number

```java
class Factorial
{
public static void main(String[] args)
{
int n ;
Scanner sc = new Scanner ( System.in );
System.out.println("Enter the number : ");
n = sc.nextInt ( );
int fact=1;
for(int i=n; i >=1;i--)
{
fact=fact* i ;
}
System.out.println("Factorial of a number : " + fact);
}
}
```

---

## Program 3: Fibonacci Series Using for Loop

```java
class Fibonacci1
{
public static void main(String[] args)
{
int a=0,b=1;
System.out.print(a+ " " +b+ " ");
for(int i=1;i<=10;i++)
{
int c=a + b;
System.out.print(c+ " ");
a=b;
b=c;
}
}
}
```

---

## Program 4: Fibonacci Series Using while Loop

```java
class Fibonacci2
{
public static void main(String[] args)
{
int a=0,b=1;
System.out.print(a+ " " +b+ " ");
int i=1;
while(i<=10)
{
int c= a +b;
System.out.print(c+ " ");
a=b;
b=c;
i++;
}
}
}
```

---

## Program 5: Check Given Number is Prime or Not

```java
class Primeno1
{
public static void main(String[] args)
{
int n ;
Scanner sc = new Scanner ( System.in );
System.out.println("Enter the number: ");
n = sc.nextInt ( );
boolean flag=true;
for(int i=2;i<n; i++)
{
if( n % i==0 )
{
flag=false;
break;
}
}
if(flag==true)
System.out.println("It is a prime number : " + n);
else
System.out.println("It is not a prime number : " + n);
}
}
```

---

## Program 6: Check Given Number is Prime or Not (Range of Input)

```java
class Primeno2
{
public static void main(String[] args)
{
for(int k=2;k<=100;k++)
{
int n=k;
boolean flag=true;
for(int i=2;i<n ; i++)
{
if(n % i ==0)
{
flag=false;
break;
}
}
if(flag==true)
{
System.out.println("It is a prime number : " +n);
}
}
}
}
```

---

## Program 7: Find Sum of Digits of a Given Number

```java
class Sum
{
public static void main(String[] args)
{
int n ;
Scanner sc = new Scanner ( System.in );
System.out.println("Enter the number : ");
n = sc.nextInt ( );
int sum=0;
while(n!=0)  {
int rem = n % 10 ;
sum = sum + rem ;
n = n / 10;
}
System.out.println("Sum of a number : " +sum);
}
}
```

---

## Program 8: Check Whether Given Number is Armstrong or Not

```java
class Armstrongno
{
public static void main(String[] args)
{
int n ;
Scanner sc = new Scanner ( System.in );
System.out.println("Enter the number :  ");
n = sc.nextInt ( );
int copy=n;
int sum=0;
while(n!=0)
{
int rem = n % 10 ;
sum = sum + ( rem * rem * rem ) ;
n = n / 10;
}
if(sum == copy)
{
System.out.println("It is Armstrong number : "+copy);
}
else
{
System.out.println("It is not Armstrong number : "+copy);
}
}
}
```

---

## Program 9: Check Given Number is Strong or Not

```java
class Strongno
{
public static void main(String[]args)
{
int n ;
Scanner sc = new Scanner ( System.in );
System.out.println("Enter the number : ");
n = sc.nextInt ( );
int sum=0;
int fact=1;
int copy=n;
while(n!=0) {
int rem=n%10;
for(int i=rem ; i>=1;i--)
{
fact=fact*i;
}
sum=sum + rem;
n=n/10;
}
if(copy==sum) {
System.out.println("It is Strong no : " +copy);
}
else
{
System.out.println("It is not Strong no : " +copy);
}
}
}
```

---

## Program 10: Count How Many Binary Digits Are Present in Given Number

```java
class Binarycount
{
public static void main(String[]args)
{
int n ;
Scanner sc = new Scanner ( System.in );
System.out.println("Enter the number : ");
n = sc.nextInt ( );
int count=0;
while(n!=0)
{
int rem=n%10;
if(rem==0 || rem==1)
{
count++;
}
n=n/10;
}
System.out.println(count);
}
}
```

---

## Program 11: Count the Number of Digits in a Given Number

```java
class Digitcount
{
public static void main(String[] args)
{
int n ;
Scanner sc = new Scanner ( System.in );
System.out.println("Enter the number : ");
n = sc.nextInt ( );
int count=0;
while(n!=0)
{
n=n/10;
count++;
}
System.out.println("count of a number : " +count);
}
}
```

---

## Program 12: Reverse a Given Number

```java
class Reverseno
{
public static void main(String[]args)
{
int n ;
Scanner sc = new Scanner ( System.in );
System.out.println("Enter the number : ");
n = sc.nextInt ( );
int rev=0;
while(n!=0)
{
int rem=n%10;
rev=rev*10+rem;
n=n/10;
}
System.out.println("reverse of the number is : " + rev);
}
}
```

---

## Program 13: Check Whether the Given Number is Palindrome or Not

```java
class Palindromeno
{
public static void main(String[]args)
{
int n ;
Scanner sc = new Scanner ( System.in );
System.out.println("Enter the number : ");
n = sc.nextInt ( );
int rev=0;
int copy=n;
while(n!=0)
{
int rem=n%10;
rev=rev*10+rem;
n=n/10;
}
if(copy==rev)
{
System.out.println("palindrome number is : " +copy);
}
else
{
System.out.println("Not palindrome number is : " +copy);
}
}
}
```

---

## Program 14: Print the Tables

```java
class Tables
{
public static void main(String []args)
{
int n ;
Scanner sc = new Scanner ( System.in );
System.out.println("Enter the number : ");
n = sc.nextInt ( );
for(int i=1;i<=10;i++)
{
System.out.println(n+"*"+i+"="+(n*i));
}
}
}
```

---

## Program 15: Find the Power of a Number

```java
class Powerno
{
public static void main(String[] args)
{
int n , p ;
Scanner sc = new Scanner(System.in);
System.out.println("Enter the number : ");
n = sc.nextInt();
System.out.println("Enter the power : ");
p = sc.nextInt();
double result = Math.pow(n, p);
System.out.println(n+"^"+p+"="+result);
}
}
```

---

## Program 16: Compute the Quotient and Remainder

```java
class Quetrem
{
public static void main(String[] args)
{
int a , b ;
Scanner sc = new Scanner(System.in);
System.out.println("Enter the value for a and b : ");
a = sc.nextInt();
b = sc.nextInt();
int quot = a / b ;
int rem = a % b ;
System.out.println("Quotient : "+quot);
System.out.println("Remainder : "+rem);
}
}
```

---

## Program 17: Find the Simple Interest

```java
class SimpleInterest
{
public static void main(String[] args)
{
float p ,t ,r ,Si;
Scanner sc = new Scanner(System.in);
System.out.println("Enter the principal : ");
p = sc.nextFloat();
System.out.println("Enter the Time period  : ");
t = sc.nextFloat();
System.out.println("Enter the Rate of interest : ");
r = sc.nextFloat();
Si = (p*t*r)/100;
System.out.println("Simple interest is : " +Si);
}
}
```

---

## Program 18: Find the Compound Interest

```java
class Compoundinterest
{
public static void main(String[] args)
{
int p , t , n ;
double r ;
Scanner sc = new Scanner(System.in);
System.out.println("Enter the principal : ");
p = sc.nextInt();
System.out.println("Enter the Time period  : ");
t = sc.nextInt();
System.out.println("Enter the Rate of interest : ");
r = sc.nextDouble();
System.out.println("Enter the number :");
n= sc.nextInt();
double amount = p * Math.pow(1 + (r / n), n * t);
double compinterest = amount - p;
System.out.println("Compound Interest after " + t + " years : "+compinterest);
System.out.println("Amount after " + t + " years : "+amount);
}
}
```

---

## Program 19: Reverse a String Using for Loop

```java
class Reversestring1
{
public static void main(String[] args)
{
String s1 ;
Scanner sc = new Scanner(System.in);
System.out.println("Enter the String :");
s1=sc.nextLine();
String s2 = " ";
for(int i=s1.length()-1;i>=0;i--)
{
s2 = s2 + s1.charAt(i) ;
}
System.out.println("reverse String is : "+s2) ;
}
}
```

---

## Program 20: Reverse a String Using while Loop

```java
class Reversestring2
{
public static void main(String[] args)
{
String s1 ;
Scanner sc = new Scanner(System.in);
System.out.println("Enter the String :");
s1=sc.nextLine();
String s2 = " ";
int i=s1.length()-1;
while (i>=0)
{
s2 = s2 + s1.charAt(i) ;
i--;
}
System.out.println("reverse String is : "+s2 ) ;
}
}
```

---

## Program 21: Reverse a String Without Using Loop (Recursion)

```java
class Reversestring3
{
static String s1="java";
static String s2 = " ";
public static void main(String[] args)
{
int x=s1.length()-1;
disp(x);
System.out.println(s2) ;
}
static void disp(int n)
{
if( n >= 0 )
{
s2 = s2 + s1.charAt(n) ;
n--;
disp(n);
}
}
}
```

---

## Program 22: Check Whether a String is Palindrome or Not

```java
class Palindromestring
{
public static void main(String[] args)
{
String s1 ;
Scanner sc = new Scanner(System.in);
System.out.println("Enter the String :");
s1=sc.nextLine();
String s2 = " ";
for(int i=s1.length()-1;i>=0;i--)
{
s2 = s2 + s1.charAt(i);
}
if(s1.equals(s2))
{
System.out.println("It is a palindrome : "+s2) ;
}
else
{
System.out.println("It is not a palindrome : "+s2) ;
}
}
}
```

---

## Program 23: Determine Whether the Character is Lowercase or Uppercase

```java
class Character
{
public static void main(String[] args)
{
char ch='R';
if(ch>='A' && ch<='Z')
{
System.out.println("It is a uppercase character : " + ch);
}
else if(ch>='a' && ch<='z')
{
System.out.println("It is a lowercase character : " + ch);
}
}
}
```

---

## Program 24: Find the Area and Circumference of the Circle

```java
class Circle
{
public static void main(String[] args)
{
int r ;
Scanner sc = new Scanner ( System.in );
System.out.println("Enter the number : ");
r = sc.nextInt ( );
final double pi=3.142;
double area = pi*r*r;
double circum = 2*pi*r;
System.out.println("Area of the Circle : " + area);
System.out.println("Circumference of the Circle : " + circum);
}
}
```

---

## Program 25: Convert Days into Years, Months and Days

```java
class Days
{
public static void main(String[] args)
{
int totaldays ;
int days , months , years;
Scanner sc = new Scanner(System.in );
System.out.println("Enter the totaldays : ");
totaldays = sc.nextInt();
years = totaldays/365;
totaldays = totaldays%365;
months = totaldays/30;
days = totaldays%30;
System.out.println("Years : " + years);
System.out.println("Months : " + months);
System.out.println("Days : " + days);
}
}
```

---

## Program 26: Find Grade of the Student

```java
class Grade
{
public static void main(String[] args)
{
int marks ;
Scanner sc = new Scanner ( System.in );
System.out.println("Enter the marks : ");
marks = sc.nextInt ( );
if(marks>=85 && marks<=100)
System.out.println("Distinction : " + marks);
else if (marks>=60)
System.out.println("First class : " + marks);
else if(marks>=50)
System.out.println("Second class : " + marks);
else if(marks>=35)
System.out.println("Pass : " + marks);
else
System.out.println("Fail : " + marks);
}
}
```

---

## Program 27: Find the Largest of Two Numbers

```java
class Largest2no
{
public static void main(String[] args)
{
int a , b ;
Scanner sc = new Scanner ( System.in );
System.out.println("Enter the value of a and b : ");
a = sc.nextInt() ;
b = sc.nextInt() ;
int large=a;
if(b>large)
large=b;
System.out.println("Largest number is : " + large);
}
}
```

---

## Program 28: Find the Largest, Smallest and Second Largest of Three Numbers

```java
class Largest3no
{
public static void main(String[] args)
{
int a , b , c ;
Scanner sc = new Scanner ( System.in );
System.out.println("Enter the value of a , b and c : ");
a = sc.nextInt();
b = sc.nextInt();
c = sc.nextInt();
int largest=a;
int smallest=a;
if(b>largest)
largest=b;
if(c>largest)
largest=c;
if(b<smallest)
smallest=b;
if(c<smallest)
smallest=c;
int seclargest=(a + b + c) - (largest + smallest);
System.out.println("Largest number is : " + largest);
System.out.println("Second largest number is : " + seclargest);
System.out.println("Smallest number is : " + smallest);
}
}
```

---

## Program 29: Check Whether That Year is Leap Year or Not

```java
class Leapyear
{
public static void main(String[] args)
{
int year ;
Scanner sc = new Scanner ( System.in );
System.out.println("Enter the year : ");
year = sc.nextInt ( );
if(year%4 == 0 && year!=100 || year%400 == 0)
System.out.println("It is a Leap year : " + year);
else
{
System.out.println("It is not a Leap year :" + year);
}
}
}
```

---

## Program 30: Find the Square and Cube of a Number

```java
class sqrcube
{
public static void main(String[] args)
{
int a ;
Scanner sc = new Scanner ( System.in );
System.out.println("Enter the number :");
a = sc.nextInt ( );
int square = a * a;
int cube = a * a * a;
System.out.println("Square of the number : " +square);
System.out.println("Cube of the number : " +cube);
}
}
```

---

## Program 31: Convert Temperature in Fahrenheit into Celsius

```java
class Temperature
{
public static void main(String[] args)
{
double Fahren ;
Scanner sc = new Scanner ( System.in );
System.out.println("Enter the Fahrenheit :");
Fahren = sc.nextDouble();
double Celsius ;
Celsius =((5.0 / 9.0) * Fahren - 32.0);
System.out.println("Celsius : " +Celsius);
}
}
```

---

## Program 32: Convert Seconds into Hours, Minutes and Seconds

```java
class Time
{
public static void main(String[] args)
{
int totalseconds ;
int seconds , minutes , hours ;
Scanner sc = new Scanner ( System.in );
System.out.println("Enter the totalseconds :");
totalseconds = sc.nextInt() ;
seconds = totalseconds;
hours = seconds/3600 ;
seconds = seconds%3600 ;
minutes = seconds/60 ;
seconds = seconds%60 ;
System.out.println("Total seconds : " + totalseconds);
System.out.println("Hours : " + hours);
System.out.println("Minutes : " + minutes);
System.out.println("Seconds : " + seconds);
}
}
```

---

## Program 33: Find the Area of the Triangle for 3 Sides

```java
class Triangle
{
public static void main(String[] args)
{
int s1 , s2 , s3 ;
Scanner sc = new Scanner ( System.in );
System.out.println("Enter the value of s1 , s2 and s3 :");
s1 = sc.nextInt ( ) ;
s2 = sc.nextInt ( ) ;
s3 = sc.nextInt ( ) ;
int s=(s1+s2+s3)/2;
int  area = (s*(s-s1)*(s-s2)*(s-s3));
System.out.println("Area of a Triangle : " + area);
}
}
```

---

## Program 34: Swap Two Numbers Using 3rd Variable

```java
class Swap1
{
public static void main(String[] args)
{
int a ,b ;
Scanner sc = new Scanner ( System.in );
System.out.println("Enter the value of a and b : ");
a = sc.nextInt () ;
b = sc.nextInt () ;
int temp=a;
a=b;
b=temp;
System.out.println("After swapping the value of a is : "+a);
System.out.println("After swapping the value of b is : "+b);
}
}
```

---

## Program 35: Swap Two Numbers Without Using 3rd Variable

```java
class Swap2
{
public static void main(String[] args)
{
int a ,b ;
Scanner sc = new Scanner ( System.in );
System.out.println("Enter the value of a and b : ");
a = sc.nextInt () ;
b = sc.nextInt () ;
a = a + b;
b = a - b;
a = a - b;
System.out.println("After swapping the value of a is : "+a);
System.out.println("After swapping the value of b is : "+b);
}
}
```

---

## Program 36: Sort an Array in Ascending Order (Bubble Sort)

```java
class Bubblesort
{
public static void main(String[] args)
{
int [ ] arr = { 8 , 7 , 5 , 9 , 2 , 10 };
int n=arr.length-1;
for( int i=1;i<n; i++)
{
for( int j=1;j<n; j++)
{
if ( arr[ j - 1 ] > arr[ j ] )
{
int temp = arr [ j-1 ] ;
arr [ j-1 ] = arr [ j ] ;
arr [ j ] = temp ;
}
}
}
for( int i=0 ; i<arr.length; i++)
{
System.out.println( arr[ i ]+ " ");
}
}
}
```

---

## Program 37: Generate CAPTCHA or OTP

```java
class OTP
{
public static void main(String[] args)
{
String s1="ABCDEFGHIJKLMNOPQRSTUVWXYZ";
String s2= s1.toLowerCase();
String s3= "123456789";
String s4 =s1+s2+s3;
Random r = new Random ();
char [] pwd = new char[5];
for(int i=0;i<5;i++)
{
pwd[i] = s4.charAt(r.nextInt(s4.length()));
}
for(int i=0;i<5;i++)
{
System.out.println(pwd[i]);
}
}
}
```

---

## Program 38: Generate Random Numbers

```java
class GenerateRandom
{
public static void main(String[] args)
{
Random rm = new Random();
System.out.println("Random numbers are : ");
System.out.println("********************");
for(int i=1;i<=5;i++)
{
System.out.println(rm.nextInt(10));
}
}
}
```

---

## Program 39: Get the IP Address

```java
class GetMyIPAddress
{
public static void main(String[] args) throws UnknownHostException
{
InetAddress myIP = InetAddress.getLocalHost();
System.out.println("My IP address is : ");
System.out.println(myIP.getHostAddress());
}
}
```

---

## Program 40: Print the Number in Pyramid Shape

```java
class Pyramidshape
{
public static void main(String[] args)
{
int n ;
Scanner sc = new Scanner(System.in);
System.out.println("Enter the number : ");
n=sc.nextInt();
for(int i=1;i<n;i++)
{
for(int j=1;j<=n;j++)
{
System.out.print(" ");
}
for(int k=1;k<=i;k++)
{
System.out.print(" "+k+ " ");
}
for(int m=n-1;m>0;m--)
{
System.out.print(" "+m+ " ");
}
System.out.println();
}
}
}
```

---

## Program 41: Find the GCD of a Number

```java
class Gcd
{
public static void main(String[] args)
{
int a , b ;
Scanner sc = new Scanner(System.in);
System.out.println("Enter the value of a and b : ");
a = sc.nextInt();
b = sc.nextInt();
while(a != b)
{
if(a > b)
a = a - b ;
else
b = b - a ;
}
System.out.println("GCD of given numbers is : " +b);
}
}
```

---

## Program 42: Find Missing Number from the Array

```java
class Missingnum
{
public static void main(String[] args)
{
int [] arr1 = {7,5,6,1,4,2} ;
System.out.println("Missing number from array arr1 : "+missingNumber(arr1));
int [] arr2 = {5,3,1,2};
System.out.println("Missing number from array arr2 : "+missingNumber(arr2));
}
public static int missingNumber (int[]arr)
{
int n = arr.length+1;
int sum = n*(n+1)/2;
int remSum = 0;
for(int i=0;i<arr.length;i++)
{
remSum+= arr[i];
}
int missingNumber = sum -remSum;
return missingNumber;
}
}
```

---

## Program 43: Find Natural Number (Sum of Natural Numbers)

```java
class Naturalno
{
public static void main(String[] args)
{
int n ,sum = 0 ;
Scanner sc = new Scanner(System.in);
System.out.println("Enter the number: ");
n = sc.nextInt();
for(int i=0;i<=n;i++)
{
sum = sum + i ;
}
System.out.println("Sum of natural numbers is : " +sum);
}
}
```

---

## Program 44: Find the Perfect Square

```java
class Perfectsquare
{
static boolean checkPerfectSquare(double x)
{
double sq = Math.sqrt(x);
return ((sq-Math.floor(sq))==0);
}
public static void main(String[] args)
{
double num ;
Scanner sc = new Scanner(System.in);
System.out.println("Enter the number : ");
num = sc.nextDouble();
if(checkPerfectSquare(num))
System.out.println(num+" is a perfect square number");
else
System.out.println(num+" is not a perfect square number");
}
}
```

---

## Program 45: Find Whether the Number is Positive or Negative

```java
class Posneg
{
public static void main(String[] args)
{
int num ;
Scanner sc = new Scanner(System.in);
System.out.println("Enter the number : ");
num = sc.nextInt();
if(num>0)
{
System.out.println(num+ " is a positive number");
}
if(num<0)
{
System.out.println(num+ " is a negative number");
}
}
}
```

---

## Program 46: Addition of 2 Matrices

```java
class Add2matrix
{
public static void main(String[] args)
{
int rows , cols , c ,d ;
Scanner sc = new Scanner (System.in);
System.out.println("Enter the number for rows and columns : ");
rows = sc.nextInt();
cols = sc.nextInt();
int a [][] = new int [rows][cols] ;
int b [][] = new int [rows][cols] ;
int sum [][] = new int [rows][cols] ;
System.out.println("Enter the elements of 1st matrix : ");
for(c=0;c<rows;c++)
for(d=0;d<cols;d++)
a[c][d] = sc.nextInt();
System.out.println("Enter the elements of 2nd matrix : ");
for(c=0;c<rows;c++)
for(d=0;d<cols;d++)
b[c][d] = sc.nextInt();
for(c=0;c<rows;c++)
for(d=0;d<cols;d++)
sum[c][d] = a[c][d] + b[c][d] ;
System.out.println("Sum of the matrices : ");
for(c=0;c<rows;c++)
{
for(d=0;d<cols;d++)
System.out.println(sum[c][d]+ "\t");
}
}
}
```

---

## Program 47: Multiplication of 2 Matrices

```java
class Multiply2matrix
{
public static void main(String[] args)
{
int m , n , p , q , sum = 0 , c ,d , k ;
Scanner sc = new Scanner (System.in);
System.out.println("Enter the number for rows and columns of 1st matrix : ");
m = sc.nextInt();
n = sc.nextInt();
int a [][] = new int [m][n] ;
System.out.println("Enter the numbers of 1st matrix : ");
for(c=0;c<m;c++)
for(d=0;d<n;d++)
a[c][d] = sc.nextInt();
System.out.println("Enter the number for rows and columns of 2nd matrix : ");
p = sc.nextInt();
q = sc.nextInt();
if (n!=p)
System.out.println("matrices entered order can't be multiplied with each other");
else
{
int b [][] = new int [p][q];
int multiply[][] = new int[m][q];
System.out.println("Enter the elements of 2nd matrix : ");
for(c=0;c<p;c++)
for(d=0;d<q;d++)
b[c][d] = sc.nextInt();
for(c=0;c<m;c++)
{
for(d=0;d<q;d++)
{
for(k=0;k<p;k++)
{
sum = sum + a[c][k] * b[k][d] ;
}
multiply[c][d] = sum;
sum=0;
}
}
System.out.println("Multiplication of matrices: ");
for(c=0;c<m;c++)
{
for(d=0;d<q;d++)
System.out.println(multiply[c][d]+"\t");
System.out.println("\n");
}
}
}
}
```

---

## Program 48: Linear Search / Count How Many Times a Character is Repeated

```java
class Linersearch
{
public static void main(String[] args)
{
String str ;
Scanner sc = new Scanner(System.in);
System.out.println("Enter the String : ");
str = sc.nextLine();
int count=0;
char[]arr=str.toCharArray();
for (int i=0;i<arr.length; i++)
{
if(arr[i]=='a')
{
count++;
}
System.out.println(count);
}
}
}
```

---

## Program 49: Find the Character Position in the String

```java
class CharString
{
public static void main(String[] args)
{
String str ;
Scanner sc = new Scanner(System.in);
System.out.println("Enter the String : ");
str = sc.nextLine();
for(int i=0;i<str.length();i++)
{
char ch = str.charAt(i);
System.out.println("Character at "+i+" Position : " +ch);
}
}
}
```

---

## Program 50: Replace char 'A' with 'O' in the Given String

```java
class Replacechar
{
public static void main(String[] args)
{
String s1 ="java";
String s2 = " " ;
char [] arr = s1.toCharArray();
for (int i=0;i<arr.length;i++)
{
if(arr[i]=='a')
{
s2 = s2 + 'o' ;
}
else
{
s2 = s2 + arr[i];
}
}
System.out.println(s2);
}
}
```

---

## Quick Reference

| # | Class Name | Topic |
|---|-----------|-------|
| 1 | Oddeven | Odd / Even check |
| 2 | Factorial | Factorial using for loop |
| 3 | Fibonacci1 | Fibonacci using for loop |
| 4 | Fibonacci2 | Fibonacci using while loop |
| 5 | Primeno1 | Prime number check |
| 6 | Primeno2 | Prime numbers in range 2–100 |
| 7 | Sum | Sum of digits |
| 8 | Armstrongno | Armstrong number check |
| 9 | Strongno | Strong number check |
| 10 | Binarycount | Count binary digits |
| 11 | Digitcount | Count digits |
| 12 | Reverseno | Reverse number |
| 13 | Palindromeno | Palindrome number |
| 14 | Tables | Multiplication table |
| 15 | Powerno | Power using Math.pow |
| 16 | Quetrem | Quotient & remainder |
| 17 | SimpleInterest | Simple interest |
| 18 | Compoundinterest | Compound interest using Math.pow |
| 19 | Reversestring1 | Reverse string (for loop) |
| 20 | Reversestring2 | Reverse string (while loop) |
| 21 | Reversestring3 | Reverse string (recursion) |
| 22 | Palindromestring | Palindrome string check |
| 23 | Character | Uppercase / Lowercase check |
| 24 | Circle | Area & circumference |
| 25 | Days | Days → years, months, days |
| 26 | Grade | Student grade |
| 27 | Largest2no | Largest of 2 numbers |
| 28 | Largest3no | Largest, smallest, 2nd largest of 3 |
| 29 | Leapyear | Leap year check |
| 30 | sqrcube | Square and cube |
| 31 | Temperature | Fahrenheit to Celsius |
| 32 | Time | Seconds to hours/minutes/seconds |
| 33 | Triangle | Area of triangle (Heron's formula) |
| 34 | Swap1 | Swap with 3rd variable |
| 35 | Swap2 | Swap without 3rd variable |
| 36 | Bubblesort | Bubble sort ascending |
| 37 | OTP | CAPTCHA / OTP generator |
| 38 | GenerateRandom | Random numbers |
| 39 | GetMyIPAddress | Get system IP address |
| 40 | Pyramidshape | Number pyramid pattern |
| 41 | Gcd | GCD of two numbers |
| 42 | Missingnum | Missing number from array |
| 43 | Naturalno | Sum of natural numbers |
| 44 | Perfectsquare | Perfect square check |
| 45 | Posneg | Positive or negative check |
| 46 | Add2matrix | Addition of 2 matrices |
| 47 | Multiply2matrix | Multiplication of 2 matrices |
| 48 | Linersearch | Linear search / char count |
| 49 | CharString | Character position in string |
| 50 | Replacechar | Replace 'a' with 'o' in string |
