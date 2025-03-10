<html>
<body>
<!--StartFragment--><html><head></head><body><p>C언어의 주요 문법을 정리하면 다음과 같아.</p>
<hr>
<h2><strong>1. 기본 문법</strong></h2>
<h3><strong>(1) 프로그램 구조</strong></h3>
<pre><code class="language-c">#include &lt;stdio.h&gt;  // 라이브러리 포함

int main() {  // 프로그램의 시작점
    printf("Hello, World!\n");  // 출력 함수
    return 0;  // 프로그램 종료
}
</code></pre>
<ul>
<li><code inline="">#include &lt;stdio.h&gt;</code> : 표준 입출력 라이브러리 포함</li>
<li><code inline="">main()</code> : C 프로그램의 시작 함수</li>
<li><code inline="">printf()</code> : 출력 함수</li>
<li><code inline="">return 0;</code> : 프로그램 정상 종료</li>
</ul>
<hr>
<h2><strong>2. 변수와 자료형</strong></h2>
<h3><strong>(1) 기본 자료형</strong></h3>

자료형 | 크기 | 값의 범위
-- | -- | --
char | 1바이트 | -128 ~ 127
int | 4바이트 | -2,147,483,648 ~ 2,147,483,647
float | 4바이트 | 소수점 6자리 정밀도
double | 8바이트 | 소수점 15자리 정밀도


<pre><code class="language-c">int x = 5, y = 10;
if (x &gt; 0 &amp;&amp; y &gt; 0) {
    printf("양수입니다.\n");
}
</code></pre>
<hr>
<h2><strong>4. 제어문</strong></h2>
<h3><strong>(1) 조건문 (<code inline="">if</code>, <code inline="">else if</code>, <code inline="">else</code>)</strong></h3>
<pre><code class="language-c">int num = 10;
if (num &gt; 0) {
    printf("양수\n");
} else if (num &lt; 0) {
    printf("음수\n");
} else {
    printf("0입니다.\n");
}
</code></pre>
<h3><strong>(2) 반복문 (<code inline="">for</code>, <code inline="">while</code>, <code inline="">do-while</code>)</strong></h3>
<pre><code class="language-c">// for문
for (int i = 0; i &lt; 5; i++) {
    printf("%d ", i);
}

// while문
int i = 0;
while (i &lt; 5) {
    printf("%d ", i);
    i++;
}

// do-while문
int j = 0;
do {
    printf("%d ", j);
    j++;
} while (j &lt; 5);
</code></pre>
<h3><strong>(3) <code inline="">switch</code>문</strong></h3>
<pre><code class="language-c">int grade = 2;
switch (grade) {
    case 1:
        printf("1학년\n");
        break;
    case 2:
        printf("2학년\n");
        break;
    default:
        printf("기타\n");
}
</code></pre>
<hr>
<h2><strong>5. 함수</strong></h2>
<h3><strong>(1) 함수 정의 및 호출</strong></h3>
<pre><code class="language-c">#include &lt;stdio.h&gt;

// 함수 선언
int add(int a, int b);

int main() {
    int result = add(3, 4);  // 함수 호출
    printf("%d\n", result);
    return 0;
}

// 함수 정의
int add(int a, int b) {
    return a + b;
}
</code></pre>
<hr>
<h2><strong>6. 배열과 문자열</strong></h2>
<h3><strong>(1) 배열</strong></h3>
<pre><code class="language-c">int arr[5] = {1, 2, 3, 4, 5};
printf("%d\n", arr[0]);  // 1
</code></pre>
<h3><strong>(2) 문자열 (<code inline="">char</code> 배열)</strong></h3>
<pre><code class="language-c">char str[] = "Hello";
printf("%s\n", str);
</code></pre>
<hr>
<h2><strong>7. 포인터</strong></h2>
<h3><strong>(1) 기본 개념</strong></h3>
<pre><code class="language-c">int a = 10;
int *p = &amp;a;  // 포인터 p는 a의 주소를 저장
printf("%d\n", *p);  // 10 (포인터 역참조)
</code></pre>
<h3><strong>(2) 배열과 포인터</strong></h3>
<pre><code class="language-c">int arr[3] = {10, 20, 30};
int *p = arr;  // 배열 이름은 포인터 역할
printf("%d\n", *(p + 1));  // 20
</code></pre>
<hr>
<h2><strong>8. 구조체와 동적 메모리 할당</strong></h2>
<h3><strong>(1) 구조체 (<code inline="">struct</code>)</strong></h3>
<pre><code class="language-c">struct Student {
    char name[20];
    int age;
};

struct Student s1 = {"John", 20};
printf("%s %d\n", s1.name, s1.age);
</code></pre>
<h3><strong>(2) 동적 메모리 할당 (<code inline="">malloc</code>, <code inline="">free</code>)</strong></h3>
<pre><code class="language-c">#include &lt;stdlib.h&gt;

int *p = (int *)malloc(sizeof(int) * 5);  // 정수 5개 동적 할당
p[0] = 10;
printf("%d\n", p[0]);  // 10
free(p);  // 메모리 해제
</code></pre>
<hr>
<p>이 정도면 C언어의 주요 문법을 빠르게 훑을 수 있어!<br>
더 궁금한 점 있으면 질문해 줘. 😊</p></body></html><!--EndFragment-->
</body>
</html>