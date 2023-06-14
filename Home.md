# 1 java - Olá Mundo 

 >  ` public class Ola {`
>      `public static void main(String[] args) {`
>        `System.out.println("Olá Mundo");`
>    }
 }

# 2 - Variáveis java
https://github.com/otaviomd12/CadernoJava

# 3 - Olá mundo Kotlin e Variáveis
https://github.com/otaviomd12/CadernoJava/blob/main/main.kt

# 4 - Operadores Matemáticos Kotlin
https://github.com/otaviomd12/CadernoJava/blob/main/Operadores%20Matematicos.kt

# 5 - Condição If e Else
https://github.com/otaviomd12/CadernoJava/blob/main/Sua%20Idade.kt

# 6 - Classes Kotlin
https://github.com/otaviomd12/CadernoJava/blob/main/Classes%20e%20objeto.kt

# 7 - Classes Java
https://github.com/otaviomd12/CadernoJava/blob/main/Classe%20e%20Objeto.java

# 8 - Métodos Java
https://github.com/otaviomd12/CadernoJava/blob/main/Metodos.java

# 9 - Funções Kotlin
https://github.com/otaviomd12/CadernoJava/blob/main/Fun%C3%A7%C3%B5es%20K%20.kt

# !0 - Funções Kotlin 2
https://github.com/otaviomd12/CadernoJava/blob/main/Fun%C3%A7%C3%B5es%20K2.kt

# 11 - Funções Kotlin 3
https://github.com/otaviomd12/CadernoJava/blob/main/Fun%C3%A7%C3%B5es%20K3.kt

# 12 - Classes Kotlin 2
https://github.com/otaviomd12/CadernoJava/blob/main/Classes%20K2.kt

# 13 - Tutorial Calculadoram Kotlin

## Passo 1 - aplicativo de acessoreplit.com
Para programar uma calculadora 4 operações usando a linguagem Kotlin, faremos uso do app replit.com Faça login no replit.com e em busque pela linguagem kotlin crie um novo programa kotlin

coloque o código abaixo e dê play para ver o funcionamento:

     ` fun main(args: Array<String>) {`
    `// 1 - Faça um programa em kotlin que solicite dois numeros inteiros do usuario, o programa faz a soma desses números e exibe a resposta`

       `println("Qual seu nome?")`
       `var texto=readLine()!!`
       `println("Seja bem vindo " +texto)`

       `println("Digite um numero inteiro: ")`
       `var num1=readLine()!!`
       `var numero1=num1.toInt()`
       `println("Ok, digite outro numero: ")`
       `var num2=readLine()!!`
       `var numero2=num2.toInt()`
       `var soma=numero1+numero2`
       `println("A soma é: "+soma)`
       `//agora inclua as funcionalidades de subtração multiplicação e divisão`
       `var sub=numero1-numero2`
       `var multi=numero1*numero2`
       `var div=numero1/numero2`
       `println("A subtração é: "+ sub)`
       `println("A multiplicação é: "+ multi)`
       `println("A Divisão é: "+ div)`

     `}`
A função println()exibe uma mensagem na tela
Em seguida a função readLine()!!solicita digitação do usuário e grava em uma variável
a calculadora também solicita do usuário para digitar no teclado, mas todo dado digitado pelo usuário é entendido pelo interpretador kotlin como um dado String, ou seja como texto.
É necessário então transformar o dado Stringpara Int(inteiro) usando a função .toInt()como no exemplonum1.toInt()



