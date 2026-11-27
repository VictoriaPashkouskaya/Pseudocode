# ComprobarNumero

A simple number guessing game created with **PSeInt**.
The program asks the user to enter a number between 1 and 10.
- If the user enters **5**, they win the game.
- If the number is different from 5, the program displays a losing message and asks again.
- The game continues until the correct number is entered.
## ⚙️ Technologies
- PSeInt
- Pseudocode
- Conditional statements (`Si / SiNo`)
- Repetition loop (`Repetir / Hasta Que`)

##  Code

```pseint
Algoritmo ComprobarNumero
    Definir num Como Entero

    Repetir
        Escribir "Pass number 1-10......UP TO YOUUUUUU:"
        Leer num

        Si num = 5 Entonces
            Escribir "You have won! Congratulations: ", num
        SiNo
            Escribir "LOOSERRRRR!! Try again!"
        FinSi

    Hasta Que num = 5
FinAlgoritmo
```

##  Objective

Practice basic programming logic, conditional statements and repetition loops while having fun.

**Keep trying... unless you find number 5!** 😎
