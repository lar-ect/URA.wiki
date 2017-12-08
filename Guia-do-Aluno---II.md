## **INTRODUÇÃO**
 Neste guia iremos aprender sobre laços condicionais, operadores lógicos e máquina de estados, certifique-se de entender bem os conceitos, eles serão fundamentais.

### **1. ESTRUTURA DE DECISÃO** 
As estruturas de decisões são usadas para comparar sentenças e executar o conteúdo caso sejam verdadeiras.

Neste guia, abordaremos o **IF** e **ELSE**.


 ### **1.2.  ESTRUTURA  IF**

O if é referente ao “se” da nossa língua, ele executa o comando anexo caso sua sentença seja verdadeira, caso contrário todo o if é pulado.
A estrutura do if é bastante simples, vejamos:

        if( **condição(s) a ser(s) satisfeita(s)**) // Não há ponto e vírgula ;
        {             //Abre o laço.
               //Dentro dos { } ficam os comandos 
        }             //Fecha o laço.



 ### **1.2.  ESTRUTURA  ELSE**
O else é referente ao “senão” da nossa língua, ele executa o comando anexo, caso nenhum dos ifs sejam satisfeitos.

        else //Não há condições, irá executar caso todos os ifs sejam negados
        {//Abre
            //Dentro dos {} ficam os comandos.
        } //Fecha

## 2.OPERADORES LÓGICOS

Operadores lógicos são muito utilizados em laços condicionais, com eles podemos moldar as condições que serão necessárias para a execução do comando. Para isso vamos estudar os 3 operadores lógicos principais: **NOT, AND e OR.**

  Lembre-se que para o if executar o comando toda a sentença entre os parênteses deve ser verdadeira, ou seja, a saída deve ser 1.

## 2.1. NOT
NOT “ **!** “ é o operador lógico mais simples de todos, sua função é inverter a saída, se é 0 ,passa a ser 1 e vice-versa. 

EX1.

        int x = 3;
        if(  x==3  )  // Observe que estamos comparando se o valor de x for igual a 3
        {
        Serial.println(“O valor de x é 3);
        }

RESULTADO: “ O valor de x é 3” será exibido na tela!

EX2.

        int x = 3;
        if( ! ( x==3 ) )  // Observe que agora estamos invertendo a saída com o NOT “!”.
        {
        Serial.println(“O valor de x é 3);
        }
    
RESULTADO: Nada será exibido na tela, a condição foi falsa “ 0 “ o if é pulado.



## 2.2. AND

   O operador **AND** “ **&&** “ é bastante utilizado quando uma condição é dependente da outra, ele é utilizado para relacionar duas ou mais condições.

EX1.

        int x = 3;
        int y = 2;
        if(  x==3 && y ==2 )        
        {
        Serial.println(“A soma de x e y é 5”);
        }

RESULTADO: “A soma de x e y é 5” será exibido na tela!

EX2.

        int x = 3;
        int y=2;
        if( x == 3 && y == 1)  // A sentença é falsa, pois o segundo termo é falso.          
        {
        Serial.println(“A soma de x e y é 5”);
        }
    
RESULTADO: Nada será exibido na tela, a condição foi falsa “ 0 “ o if é pulado.


## 2.2. OR

O operador **OR** “**||**” é utilizado quando uma condição é independente da outra, assim como o **AND** ele é utilizado para relacionar duas ou mais condições.

EX1.

        int x = 3;
        int y = 2;
        if(  x==3 || y ==2 )  // As duas condições são verdadeiras.
        {
        Serial.println(“Oi”);
        }

RESULTADO: “Oi” será exibido na tela!

EX2.

        int x = 3;
        int y=2; 
        if( x == 1 || y == 2)   // Apesar de uma condição ser falsa a outra é verdadeira.
        {
        Serial.println(“Oi”);
        }
    
RESULTADO: “Oi” será exibido na tela!

EX3.

        int x = 3;
        int y=2; 
        if( x == 1 || !(y == 2))   // Duas condições falsas, o if será falso.
        {
        Serial.println(“Oi”);
        }
    
RESULTADO: Nada será exibido na tela, a condição foi falsa “ 0 “ o if é pulado.

## 3. TABELA VERDADE  DOS OPERADORES

  <a href="http://imgbb.com/"><img src="http://image.ibb.co/db6vkG/Captura_de_tela_de_2017_12_08_14_10_17.png" alt="Captura_de_tela_de_2017_12_08_14_10_17" border="0"></a>

### 4. MÁQUINA DE ESTADOS

<a href="http://imgbb.com/"><img src="http://image.ibb.co/mNBBQG/Captura_de_tela_de_2017_12_08_14_11_22.png" alt="Captura_de_tela_de_2017_12_08_14_11_22" border="0"></a>

**Diagrama de uma máquina de estados de uma máquina de refrigerantes**


A máquina de estados é um termo referente a um modelo matemático de uma máquina abstrata que transita seu estado.
Para colocar a máquina para funcionar precisamos obedecer 3 pilares básicos:
Deve existir um estado inicial.
Deve existir um número finito de estados. (quanto maior mais complexo)
Deve haver meio de transição de estados.

[Exemplo de código de Maquina de Estado](https://gist.github.com/willcribeiro/f8973e45da7af70971dbb18747a61e79)

Resumindo, o botão só vai desligar o sistema se o estado for 3, mas caso você digite a letra D, independente do estado,o sistema vai desligar.

