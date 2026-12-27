# JOBSHEET 12 - FUNCTIONS 1

![Java](https://img.shields.io/badge/Java-21-orange?logo=openjdk&logoColor=white)
![Topic](https://img.shields.io/badge/Topic-Functions_1-blue)
![Jobsheet](https://img.shields.io/badge/Jobsheet-12-success)
![Class](https://img.shields.io/badge/Class-TI__1I-purple)

## Student Identity

- **Name:** Raul Ibrahim Hernov
- **NIM:** 264107020258
- **Study Program:** D-IV Informatics Engineering
- **Class:** TI_1I
- **Attendance Number:** 25

---

## 1. OBJECTIVE

In this practicum, I learn:

1. How to use `static` functions in Java with parameters and return values.
2. How to write programs with `static` functions and run those functions.
3. How to use varargs parameters, and how to compare a program written with functions and without functions.

> [!NOTE]
> All outputs in this report come from real runs of my programs. All files are in the package `Jobsheet12`, and my attendance number is 25 (an odd number), so the file names end with `25`. In some outputs, the 9 lines of the cafe menu are shortened to `...` when they are exactly the same as in Experiment 1.

---

## 2. LABS & ACTIVITIES

### 2.1 Experiment 1: Creating a Function Without Parameters

In this experiment, I make a function `Menu()` that shows the cafe menu list. The function has no parameter and no return value.

#### 2.1.1 Program Code Java

File name: `Cafe25.java`

```java
package Jobsheet12;

public class Cafe25 {
    public static void Menu() {
        System.out.println("===== CAFE RESTAURANT MENU =====");
        System.out.println("1. Black Coffee - Rp 15,000");
        System.out.println("2. Cappuccino - Rp 20,000");
        System.out.println("3. Latte - Rp 22,000");
        System.out.println("4. Teh Tarik - Rp 12,000");
        System.out.println("5. Toast - Rp 10,000");
        System.out.println("6. Fried Noodles - Rp 18,000");
        System.out.println("================================");
        System.out.println("Please choose the menu you would like.");
    }

    public static void main(String[] args) {
        Menu();
    }
}
```

The program starts from the `main` function. Inside `main`, the call `Menu();` runs all the statements inside the `Menu` function.

#### 2.1.2 Execution Result / Screenshot Output

```
===== CAFE RESTAURANT MENU =====
1. Black Coffee - Rp 15,000
2. Cappuccino - Rp 20,000
3. Latte - Rp 22,000
4. Teh Tarik - Rp 12,000
5. Toast - Rp 10,000
6. Fried Noodles - Rp 18,000
================================
Please choose the menu you would like.
```

#### 2.1.3 Answers to Questions / Reflection Questions

$\color{#0969da}{\textbf{Question 1:}}$ **Does a function without parameters always have to be of type void? Explain, then give one example of a parameterless function that returns a value in the context of the cafe program (for example, menuCount() which returns the value 6).**

$\color{#1a7f37}{\textbf{Answer:}}$ No. The return type does not depend on the parameters. A function without parameters can return a value, as long as the return type is written (for example `int`) and the function uses `return`. The type is `void` only when the function does not return anything.

Example in the cafe program:

```java
public static int menuCount() {
    return 6;
}

public static void main(String[] args) {
    System.out.println("Number of menu items: " + menuCount());
}
```

```
Number of menu items: 6
```

The function `menuCount()` has no parameter, but it returns the number 6, and `main` can use that value.

$\color{#0969da}{\textbf{Question 2:}}$ **Call the Menu() function three times inside the main function, then run the program. Compare it with displaying the menu list three times by writing the statements directly in main without a function: how many lines of code must be written in each approach? What are the benefits of using functions?**

$\color{#1a7f37}{\textbf{Answer:}}$ I call the function three times in `main`:

```java
public static void main(String[] args) {
    Menu();
    Menu();
    Menu();
}
```

```
===== CAFE RESTAURANT MENU =====
1. Black Coffee - Rp 15,000
2. Cappuccino - Rp 20,000
3. Latte - Rp 22,000
4. Teh Tarik - Rp 12,000
5. Toast - Rp 10,000
6. Fried Noodles - Rp 18,000
================================
Please choose the menu you would like.
===== CAFE RESTAURANT MENU =====
1. Black Coffee - Rp 15,000
2. Cappuccino - Rp 20,000
3. Latte - Rp 22,000
4. Teh Tarik - Rp 12,000
5. Toast - Rp 10,000
6. Fried Noodles - Rp 18,000
================================
Please choose the menu you would like.
===== CAFE RESTAURANT MENU =====
1. Black Coffee - Rp 15,000
2. Cappuccino - Rp 20,000
3. Latte - Rp 22,000
4. Teh Tarik - Rp 12,000
5. Toast - Rp 10,000
6. Fried Noodles - Rp 18,000
================================
Please choose the menu you would like.
```

The menu list is shown three times. Comparison (I count the `System.out.println` statements):

| Approach | Statements to write |
|---|---|
| With function | 9 statements inside `Menu()` + 3 calls in `main` = **12** |
| Without function (direct in `main`) | 9 statements x 3 times = **27** |

The benefits of using functions:

- **Reuse:** the code is written one time and can be called many times.
- **Shorter code:** the program is shorter and easier to read.
- **Easier to change:** if the menu changes (for example a new price), we change it in one place. Without a function, we must change all three copies, and it is easy to forget one.
- **Easier to test and understand:** a function has a name that explains what it does.

$\color{#0969da}{\textbf{Question 3:}}$ **Remove the static keyword from the Menu() function, then compile the program. What error message appears? Explain why this error occurs.**

$\color{#1a7f37}{\textbf{Answer:}}$ When I change `public static void Menu()` into `public void Menu()`, the compiler shows this error:

```
Cafe25.java:17: error: non-static method Menu() cannot be referenced from a static context
        Menu();
        ^
1 error
```

The reason: `main` is a `static` function, so it belongs to the class and runs without making an object. A function without `static` is a non-static (instance) function. It belongs to an object, so it can only be called through an object. Inside `main` there is no object, so Java does not know which object should run `Menu()`.

There are two ways to fix it: add `static` to `Menu()` (the way used in this jobsheet), or make an object first (`new Cafe25().Menu();`).

$\color{#0969da}{\textbf{Question 4:}}$ **Move the declaration of the Menu() function below the main function, then run the program. Does the result change? Describe the execution flow of the program, from the moment it starts until the menu list appears on the screen, then explain why the order in which functions are written inside a class does not affect their execution order.**

$\color{#1a7f37}{\textbf{Answer:}}$ I move `Menu()` below `main`:

```java
public class Cafe25 {
    public static void main(String[] args) {
        Menu();
    }

    public static void Menu() {
        // the same 9 println statements
    }
}
```

The result does **not** change. The output is exactly the same menu list as in Experiment 1.

The execution flow:

1. Java starts the program and looks for the `main` function. It is the entry point of every Java program.
2. Java runs the statements in `main` from the first line. The first (and only) statement is `Menu();`.
3. Java jumps to the `Menu()` function, runs its 9 `println` statements one by one, and the menu list appears on the screen.
4. After the last statement of `Menu()`, Java returns to `main`.
5. There are no more statements in `main`, so the program ends.

The order of the functions in the file does not affect the execution order because Java compiler reads the whole class first, so it knows all the functions before the program runs. A function only runs when it is called, and the program always starts from `main`, wherever `main` is written. The place of a function in the file is only about the way we organize the code.

---

### 2.2 Experiment 2: Creating a Function With Parameters

In this experiment, I change the `Menu` function so it receives a customer name (`String`) and member status (`boolean`).

#### 2.2.1 Program Code Java

```java
package Jobsheet12;

public class Cafe25 {
    public static void Menu(String customerName, boolean isMember) {
        System.out.println("Welcome, " + customerName + "!");

        if (isMember) {
            System.out.println("You are a member, enjoy 10% off every purchase!");
        }

        System.out.println("===== CAFE RESTAURANT MENU =====");
        System.out.println("1. Black Coffee - Rp 15,000");
        System.out.println("2. Cappuccino - Rp 20,000");
        System.out.println("3. Latte - Rp 22,000");
        System.out.println("4. Teh Tarik - Rp 12,000");
        System.out.println("5. Toast - Rp 10,000");
        System.out.println("6. Fried Noodles - Rp 18,000");
        System.out.println("================================");
        System.out.println("Please choose the menu you would like.");
    }

    public static void main(String[] args) {
        Menu("Andi", true);
    }
}
```

#### 2.2.2 Execution Result / Screenshot Output

With `Menu("Andi", true);`:

```
Welcome, Andi!
You are a member, enjoy 10% off every purchase!
===== CAFE RESTAURANT MENU =====
...
Please choose the menu you would like.
```

After I change the call to `Menu("Budi", false);`:

```
Welcome, Budi!
===== CAFE RESTAURANT MENU =====
...
Please choose the menu you would like.
```

The difference: for Andi (a member), the program shows the member message. For Budi (not a member), the line "You are a member, enjoy 10% off every purchase!" does not appear. The menu list is the same in both outputs.

#### 2.2.3 Answers to Questions / Reflection Questions

$\color{#0969da}{\textbf{Question 1:}}$ **What is the purpose of parameters in a function? Explain by referring to the parameters customerName and isMember of the Menu() function: how do the values passed from main affect the output? Compare the results of Menu("Andi", true) and Menu("Budi", false) in step 4.**

$\color{#1a7f37}{\textbf{Answer:}}$ Parameters let a function receive data from outside, so the same function can work with different values and give different results. The function does not need to be rewritten for every customer.

- `customerName` changes the greeting. With `"Andi"` the output is `Welcome, Andi!`, and with `"Budi"` it is `Welcome, Budi!`.
- `isMember` controls the `if`. When it is `true`, the member message is shown. When it is `false`, the message is skipped.

So the values from `main` decide which lines appear on the screen. In step 4, `Menu("Andi", true)` shows the greeting for Andi and the member message. `Menu("Budi", false)` shows the greeting for Budi without the member message.

$\color{#0969da}{\textbf{Question 2:}}$ **Explain the difference between a parameter and an argument by pointing directly at the declaration Menu(String customerName, boolean isMember) and the call Menu("Andi", true).**

$\color{#1a7f37}{\textbf{Answer:}}$

| Term | Meaning | In this program |
|---|---|---|
| Parameter | The variable written in the function declaration. It is a placeholder that waits for a value. | `String customerName` and `boolean isMember` in `Menu(String customerName, boolean isMember)` |
| Argument | The real value that is given when the function is called. | `"Andi"` and `true` in `Menu("Andi", true)` |

When the function is called, the first argument `"Andi"` goes into `customerName`, and the second argument `true` goes into `isMember`.

$\color{#0969da}{\textbf{Question 3:}}$ **Try the following two calls one at a time: Menu() and Menu(true, "Andi"). Write down the error message that appears for each call. Based on these two errors, what rules must arguments follow when calling a function?**

$\color{#1a7f37}{\textbf{Answer:}}$ The call `Menu();` gives this error:

```
Cafe25.java:23: error: method Menu in class Cafe25 cannot be applied to given types;
        Menu();
        ^
  required: String,boolean
  found:    no arguments
  reason: actual and formal argument lists differ in length
1 error
```

The call `Menu(true, "Andi");` gives this error:

```
Cafe25.java:23: error: method Menu in class Cafe25 cannot be applied to given types;
        Menu(true, "Andi");
        ^
  required: String,boolean
  found:    boolean,String
  reason: argument mismatch; boolean cannot be converted to String
1 error
```

The rules for arguments:

1. **The number** of arguments must be the same as the number of parameters (the first error: 0 arguments, but 2 are needed).
2. **The order** of the arguments must follow the order of the parameters.
3. **The type** of each argument must match the type of its parameter (the second error: `true` is a `boolean`, but the first parameter is a `String`).

$\color{#0969da}{\textbf{Question 4:}}$ **Modify the program as follows: a. Add a parameter visitHour (int) to the Menu() function. If visitHour is between 14 and 16, display the message "Happy Hour! 20% discount on all drinks". b. Change the main function so that the customer name, member status (y/n), and visit hour are read from the keyboard using Scanner, then passed as arguments to Menu(). c. Test the program for a customer named "Budi" who is a member and arrives at 15:00.**

$\color{#1a7f37}{\textbf{Answer:}}$ **a.** I add the third parameter `visitHour` and one more `if`:

```java
public static void Menu(String customerName, boolean isMember, int visitHour) {
    System.out.println("Welcome, " + customerName + "!");

    if (isMember) {
        System.out.println("You are a member, enjoy 10% off every purchase!");
    }
    if (visitHour >= 14 && visitHour <= 16) {
        System.out.println("Happy Hour! 20% discount on all drinks");
    }

    // the menu list is the same as before
}
```

**b.** The `main` function reads the data with `Scanner`. The member status is read as text, and it becomes `true` only when the user types `y`:

```java
public static void main(String[] args) {
    Scanner sc = new Scanner(System.in);

    System.out.print("Enter the customer name: ");
    String customerName = sc.nextLine();
    System.out.print("Is the customer a member (y/n)? ");
    boolean isMember = sc.nextLine().equalsIgnoreCase("y");
    System.out.print("Enter the visit hour (0-23): ");
    int visitHour = sc.nextInt();

    System.out.println();
    Menu(customerName, isMember, visitHour);
    sc.close();
}
```

**c.** Test for Budi, a member, who arrives at 15:00:

```
Enter the customer name: Budi
Is the customer a member (y/n)? y
Enter the visit hour (0-23): 15

Welcome, Budi!
You are a member, enjoy 10% off every purchase!
Happy Hour! 20% discount on all drinks
===== CAFE RESTAURANT MENU =====
...
Please choose the menu you would like.
```

Both messages appear: the member message, and the Happy Hour message because 15 is between 14 and 16. I also tested a non-member at 9:00:

```
Enter the customer name: Sari
Is the customer a member (y/n)? n
Enter the visit hour (0-23): 9

Welcome, Sari!
===== CAFE RESTAURANT MENU =====
...
Please choose the menu you would like.
```

$\color{#0969da}{\textbf{Question 5:}}$ **Look at the following code snippet. Write down the output it produces, then explain why changing the value of name inside the changeName() function does not affect the variable name in the main function. Based on this result, is a parameter the same as a variable in main? Explain.**

```java
public static void changeName(String name) {
    name = "Guest";
    System.out.println("Inside the function: " + name);
}

public static void main(String[] args) {
    String name = "Andi";
    changeName(name);
    System.out.println("In main: " + name);
}
```

$\color{#1a7f37}{\textbf{Answer:}}$ The output:

```
Inside the function: Guest
In main: Andi
```

The value in `main` stays `Andi`. In Java, when a function is called, the argument is **copied** into the parameter (this is called pass by value). The parameter `name` in `changeName()` is a new local variable that only lives inside the function. The line `name = "Guest";` changes only this local copy, not the variable `name` in `main`.

So a parameter is **not** the same as a variable in `main`, even if they have the same name. They are two different variables in two different scopes. The parameter only gets its first value from the argument, and after that, they do not affect each other.

---

### 2.3 Experiment 3: Creating a Function with a Return Value

In this experiment, I make a function that returns the total price of an order, based on the menu number and the number of portions.

#### 2.3.1 Program Code Java

```java
package Jobsheet12;
import java.util.Scanner;

public class Cafe25 {
    public static void Menu(String customerName, boolean isMember) {
        // the same as Experiment 2
    }

    public static int calculateTotalPrice25(int menuChoice, int itemCount) {
        int[] itemPrices = {15000, 20000, 22000, 12000, 10000, 18000};

        int totalPrice = itemPrices[menuChoice - 1] * itemCount;
        return totalPrice;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        Menu("Andi", true);

        System.out.print("\nEnter the menu number you want to order: ");
        int menuChoice = sc.nextInt();
        System.out.print("Enter the number of items you want to order: ");
        int itemCount = sc.nextInt();

        int totalPayment = calculateTotalPrice25(menuChoice, itemCount);

        System.out.println("Total price for your order: Rp" + totalPayment);
    }
}
```

The price of each menu is saved in the array `itemPrices`. Because the array index starts from 0, the price of menu number `menuChoice` is at index `menuChoice - 1`.

#### 2.3.2 Execution Result / Screenshot Output

I order 2 portions of menu number 3 (Latte):

```
Welcome, Andi!
You are a member, enjoy 10% off every purchase!
===== CAFE RESTAURANT MENU =====
...
Please choose the menu you would like.

Enter the menu number you want to order: 3
Enter the number of items you want to order: 2
Total price for your order: Rp44000
```

The total is 22,000 x 2 = 44,000, so the result is correct.

#### 2.3.3 Answers to Questions / Reflection Questions

$\color{#0969da}{\textbf{Question 1:}}$ **State the return type and the parameters of the function calculateTotalPrice25, and explain what each parameter means in the context of the cafe program. Compare it with the Menu() function, which is of type void. When does a function need a return value, and when does it not?**

$\color{#1a7f37}{\textbf{Answer:}}$

- **Return type:** `int`. The function gives back the total price as a whole number.
- **Parameter `menuChoice` (int):** the number of the menu that the customer chooses (1 to 6).
- **Parameter `itemCount` (int):** the number of portions that the customer orders.

`Menu()` is `void` because it only does an action (prints the menu list) and does not give any value back. `calculateTotalPrice25()` calculates a number, and `main` needs this number to continue (to store it in `totalPayment` and show it).

A function needs a return value when the caller needs the result for the next process, for example to calculate, to compare, or to save. A function does not need a return value (`void`) when its job is only to do an action, like printing something on the screen.

$\color{#0969da}{\textbf{Question 2:}}$ **Do the following two experiments, then compare the results: a. Call calculateTotalPrice25 without storing its return value in the variable totalPayment. b. Delete the line return totalPrice; and then compile. Which one causes an error and which one does not? What can you conclude about the rules for using return?**

$\color{#1a7f37}{\textbf{Answer:}}$ **a.** I call the function without saving the result:

```java
calculateTotalPrice25(menuChoice, itemCount);
```

This does **not** cause an error. The program compiles and runs normally. The function still calculates the price, but the result is thrown away, so nothing can be shown:

```
Enter the menu number you want to order: 3
Enter the number of items you want to order: 2
The function was called without storing its return value.
```

**b.** When I delete the line `return totalPrice;`, the compiler shows an error:

```
Cafe25.java:27: error: missing return statement
    }
    ^
1 error
```

So the case (b) causes an error, and the case (a) does not.

The conclusion: the caller is free to ignore the returned value (but then the value is lost). But a function that has a return type other than `void` **must** return a value of that type on every possible path. If not, the code cannot be compiled.

$\color{#0969da}{\textbf{Question 3:}}$ **Run the program and enter menu number 7, then 0. What error appears and what causes it? Next, modify the program so that: a. the user can order more than one type of menu item (for example, menu items 1 and 3 at once) and the program displays the grand total of the order; b. menu numbers outside the range 1 to 6 are rejected with the message "Menu not available".**

$\color{#1a7f37}{\textbf{Answer:}}$ With menu number 7:

```
Enter the menu number you want to order: 7
Enter the number of items you want to order: 1
Exception in thread "main" java.lang.ArrayIndexOutOfBoundsException: Index 6 out of bounds for length 6
	at Jobsheet12.Cafe25.calculateTotalPrice25(Cafe25.java:26)
	at Jobsheet12.Cafe25.main(Cafe25.java:39)
```

With menu number 0:

```
Enter the menu number you want to order: 0
Enter the number of items you want to order: 1
Exception in thread "main" java.lang.ArrayIndexOutOfBoundsException: Index -1 out of bounds for length 6
	at Jobsheet12.Cafe25.calculateTotalPrice25(Cafe25.java:26)
	at Jobsheet12.Cafe25.main(Cafe25.java:39)
```

The cause: the array `itemPrices` has 6 elements, so the valid indexes are 0 to 5. The function reads `itemPrices[menuChoice - 1]`. For menu 7, the index is 6, and for menu 0, the index is -1. Both are outside the array, so Java stops the program with `ArrayIndexOutOfBoundsException`.

The modification (a) and (b): `main` uses a loop. The user enters a menu number again and again until they enter 0. A number outside 1 to 6 is rejected with "Menu not available". Every valid order is added to `grandTotal`.

```java
public static void main(String[] args) {
    Scanner sc = new Scanner(System.in);
    Menu("Andi", true);

    int grandTotal = 0;
    int menuChoice;

    do {
        System.out.print("\nEnter the menu number (0 to finish): ");
        menuChoice = sc.nextInt();

        if (menuChoice == 0) {
            break;
        }
        if (menuChoice < 1 || menuChoice > 6) {
            System.out.println("Menu not available");
            continue;
        }

        System.out.print("Enter the number of items you want to order: ");
        int itemCount = sc.nextInt();

        int subtotal = calculateTotalPrice25(menuChoice, itemCount);
        System.out.println("Subtotal: Rp" + subtotal);
        grandTotal += subtotal;
    } while (true);

    System.out.println("\nGrand total of your order: Rp" + grandTotal);
    sc.close();
}
```

```
Welcome, Andi!
You are a member, enjoy 10% off every purchase!
===== CAFE RESTAURANT MENU =====
...
Please choose the menu you would like.

Enter the menu number (0 to finish): 1
Enter the number of items you want to order: 2
Subtotal: Rp30000

Enter the menu number (0 to finish): 7
Menu not available

Enter the menu number (0 to finish): 3
Enter the number of items you want to order: 1
Subtotal: Rp22000

Enter the menu number (0 to finish): 0

Grand total of your order: Rp52000
```

The grand total is 2 x 15,000 + 1 x 22,000 = 52,000. The menu number 7 is rejected, and the program does not crash.

$\color{#0969da}{\textbf{Question 4:}}$ **Create a new function calculateDiscount(int total, String promoCode, boolean isMember) that returns the discount amount. a. If promoCode is "DISCOUNT50", the discount is 50%. If it is "DISCOUNT30", the discount is 30%. Otherwise, display "Invalid promo code" and apply no promo code discount. b. Member customers get an additional 10% discount. c. The main function displays the total price, the discount amount, and the total to be paid.**

$\color{#1a7f37}{\textbf{Answer:}}$ The function:

```java
public static int calculateDiscount(int total, String promoCode, boolean isMember) {
    int discount = 0;

    if (promoCode.equals("DISCOUNT50")) {
        discount += total * 50 / 100;
    } else if (promoCode.equals("DISCOUNT30")) {
        discount += total * 30 / 100;
    } else if (!promoCode.isEmpty()) {
        System.out.println("Invalid promo code");
    }

    if (isMember) {
        discount += total * 10 / 100;
    }
    return discount;
}
```

The `main` function asks for the name and member status first. After the orders, it asks for a promo code, then shows the total price, the discount, and the total to be paid:

```java
System.out.print("Enter the promo code (press Enter if none): ");
String promoCode = sc.nextLine().trim();

int discount = calculateDiscount(grandTotal, promoCode, isMember);
int totalToPay = grandTotal - discount;

System.out.println("Total price     : Rp" + grandTotal);
System.out.println("Discount        : Rp" + discount);
System.out.println("Total to be paid: Rp" + totalToPay);
```

Test 1: a member (Budi) orders 2 x Black Coffee and 1 x Latte, with the code `DISCOUNT30`:

```
Enter the customer name: Budi
Is the customer a member (y/n)? y

Welcome, Budi!
You are a member, enjoy 10% off every purchase!
===== CAFE RESTAURANT MENU =====
...
Please choose the menu you would like.

Enter the menu number (0 to finish): 1
Enter the number of items you want to order: 2

Enter the menu number (0 to finish): 3
Enter the number of items you want to order: 1

Enter the menu number (0 to finish): 0
Enter the promo code (press Enter if none): DISCOUNT30

Total price     : Rp52000
Discount        : Rp20800
Total to be paid: Rp31200
```

Calculation: the total is 52,000. The promo discount is 52,000 x 30 / 100 = 15,600, and the member discount is 52,000 x 10 / 100 = 5,200. The discount is 20,800, so the total to be paid is 52,000 - 20,800 = 31,200.

Test 2: not a member (Sari), 1 x Cappuccino, with a wrong code:

```
Enter the customer name: Sari
Is the customer a member (y/n)? n

Welcome, Sari!
===== CAFE RESTAURANT MENU =====
...
Please choose the menu you would like.

Enter the menu number (0 to finish): 2
Enter the number of items you want to order: 1

Enter the menu number (0 to finish): 0
Enter the promo code (press Enter if none): PROMO99
Invalid promo code

Total price     : Rp20000
Discount        : Rp0
Total to be paid: Rp20000
```

Test 3: a member (Raul), 3 x Toast, without a promo code. Only the member discount is given (30,000 x 10 / 100 = 3,000):

```
Total price     : Rp30000
Discount        : Rp3000
Total to be paid: Rp27000
```

> [!NOTE]
> The jobsheet does not say how the "additional" member discount is counted, so I use this rule: the member discount is 10% of the total price, and it is added to the promo discount. If the user presses Enter without a promo code, the program gives no promo discount and does not show the "Invalid promo code" message, because the user did not enter any code.

About the hint: the multiplication must be done **before** the division. For integers, `total * 50 / 100` is correct, but `total / 100 * 50` cuts the decimal part too early. For example, with total = 12345: `12345 * 50 / 100 = 617250 / 100 = 6172`, but `12345 / 100 * 50 = 123 * 50 = 6150`. The second way loses 22 rupiah.

---

### 2.4 Experiment 4: Varargs Functions

In this experiment, I make a function that can receive any number of arguments with the varargs parameter `String...`.

#### 2.4.1 Program Code Java

File name: `CafeVisitors25.java`

```java
package Jobsheet12;

public class CafeVisitors25 {
    static void listVisitors(String... visitorNames) {
        System.out.println("Visitor Name List:");
        for (int i = 0; i < visitorNames.length; i++) {
            System.out.println("- " + visitorNames[i]);
        }
    }

    public static void main(String[] args) {
        listVisitors("Ali", "Budi", "Citra");
        listVisitors("Andi");
        listVisitors("Doni", "Eti", "Fahmi", "Galih");
    }
}
```

#### 2.4.2 Execution Result / Screenshot Output

Step 4 (only the first call, with 3 names):

```
Visitor Name List:
- Ali
- Budi
- Citra
```

Step 6 (with the three calls):

```
Visitor Name List:
- Ali
- Budi
- Citra
Visitor Name List:
- Andi
Visitor Name List:
- Doni
- Eti
- Fahmi
- Galih
```

The same function works with 3, 1, and 4 arguments. The list is longer or shorter depending on how many names are passed.

#### 2.4.3 Answers to Questions / Reflection Questions

$\color{#0969da}{\textbf{Question 1:}}$ **Explain what the notation of the parameter String... visitorNames in Experiment 4 means. How many arguments can be passed to this function? Prove it by calling listVisitors() without any arguments: does the program produce a compile-time error, a run-time error, or does it still run? What is the output?**

$\color{#1a7f37}{\textbf{Answer:}}$ The notation `String...` means a varargs (variable-length arguments) parameter. The function can receive any number of `String` arguments, from zero to many, and Java collects all of them into one array called `visitorNames`.

I call the function without any argument:

```java
public static void main(String[] args) {
    listVisitors();
}
```

```
Visitor Name List:
```

The program does **not** have a compile-time error or a run-time error. It still runs. The array `visitorNames` is empty (length 0), so the loop runs zero times, and only the title line is printed.

$\color{#0969da}{\textbf{Question 2:}}$ **Inside the function, visitorNames is treated as an array. Prove this in the following two ways: a. Modify the listVisitors function using a for-each loop. b. Run the calls in the following code snippet: String[] guests = {"Ali", "Budi", "Citra"}; listVisitors(guests); What can you conclude about the relationship between a varargs parameter and an array?**

$\color{#1a7f37}{\textbf{Answer:}}$ **a.** A for-each loop can be used on `visitorNames`. A for-each loop works only for arrays and collections, so this proves it is an array:

```java
static void listVisitors(String... visitorNames) {
    System.out.println("Visitor Name List (" + visitorNames.length + "):");
    for (String name : visitorNames) {
        System.out.println("- " + name);
    }
}
```

The program also uses `visitorNames.length`, which is a property of an array.

**b.** I pass a real array to the function:

```java
String[] guests = {"Ali", "Budi", "Citra"};
listVisitors(guests);
```

```
Visitor Name List (3):
- Ali
- Budi
- Citra
```

The conclusion: a varargs parameter is an array inside the function. Because of this, we can use `.length` and loops, and we can also pass a ready-made array as the argument. The varargs is a more comfortable way to write the call, because the caller can write the values directly without making an array first.

$\color{#0969da}{\textbf{Question 3:}}$ **Change the function to listVisitors(int tableNumber, String... visitorNames) so that it displays the table number along with the visitor list. Then try changing its declaration to the following two forms, and compile: a. (String... visitorNames, int tableNumber) b. (String... visitorNames, int... tableNumber). Based on the results, state two rules for writing varargs parameters in Java.**

$\color{#1a7f37}{\textbf{Answer:}}$ The function with the table number (it works):

```java
static void listVisitors(int tableNumber, String... visitorNames) {
    System.out.println("Table number: " + tableNumber);
    System.out.println("Visitor Name List:");
    for (String name : visitorNames) {
        System.out.println("- " + name);
    }
}
```

```
Table number: 7
Visitor Name List:
- Ali
- Budi
- Citra
```

Form **(a)** `(String... visitorNames, int tableNumber)`:

```
CafeVisitors25.java:4: error: varargs parameter must be the last parameter
    static void listVisitors(String... visitorNames, int tableNumber) {
                                       ^
1 error
```

Form **(b)** `(String... visitorNames, int... tableNumber)`:

```
CafeVisitors25.java:4: error: varargs parameter must be the last parameter
    static void listVisitors(String... visitorNames, int... tableNumber) {
                                       ^
1 error
```

The two rules:

1. The varargs parameter **must be the last parameter** in the parameter list. Other normal parameters (like `int tableNumber`) must be written before it.
2. A function can have **only one** varargs parameter. In form (b) there are two, so one of them cannot be the last. This is why the compiler shows the same error.

$\color{#0969da}{\textbf{Question 4:}}$ **Create a function calculateTotalPurchase(int... prices) that returns the sum of all the prices passed to it. Test the function with 1, 3, and 5 arguments, then display the results in the main function.**

$\color{#1a7f37}{\textbf{Answer:}}$

```java
static int calculateTotalPurchase(int... prices) {
    int total = 0;
    for (int price : prices) {
        total += price;
    }
    return total;
}

public static void main(String[] args) {
    System.out.println("1 argument : " + calculateTotalPurchase(15000));
    System.out.println("3 arguments: " + calculateTotalPurchase(15000, 20000, 22000));
    System.out.println("5 arguments: " + calculateTotalPurchase(15000, 20000, 22000, 12000, 10000));
}
```

```
1 argument : 15000
3 arguments: 57000
5 arguments: 79000
```

Checking: 15,000 + 20,000 + 22,000 = 57,000, and 57,000 + 12,000 + 10,000 = 79,000. The same function works for any number of prices.

---

### 2.5 Experiment 5: Writing Programs with Functions versus Without Functions

In this experiment, I write the same program in two ways: without functions and with functions. The program calculates the area of a rectangle and the volume of a cuboid.

#### 2.5.1 Program Code Java

Version **without** functions (`CuboidCalculator25.java`):

```java
package Jobsheet12;
import java.util.Scanner;

public class CuboidCalculator25 {
    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);
        int length, width, height, area, volume;

        System.out.println("Enter the length");
        length = input.nextInt();

        System.out.println("Enter the width");
        width = input.nextInt();

        System.out.println("Enter the height");
        height = input.nextInt();

        area = length * width;
        System.out.println("The area of the rectangle is " + area);
        volume = length * width * height;
        System.out.println("The volume of the cuboid is " + volume);

        input.close();
    }
}
```

Version **with** functions:

```java
package Jobsheet12;
import java.util.Scanner;

public class CuboidCalculator25 {
    static int calculateArea(int length, int width) {
        int area = length * width;
        return area;
    }

    static int calculateVolume(int height, int a, int b) {
        int volume = calculateArea(a, b) * height;
        return volume;
    }

    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);

        int length, width, height, area, volume;

        System.out.println("Enter the length");
        length = input.nextInt();

        System.out.println("Enter the width");
        width = input.nextInt();

        System.out.println("Enter the height");
        height = input.nextInt();

        area = calculateArea(length, width);
        System.out.println("The area of the rectangle is " + area);

        volume = calculateVolume(height, length, width);
        System.out.println("The volume of the cuboid is " + volume);
        input.close();
    }
}
```

#### 2.5.2 Execution Result / Screenshot Output (Validation)

Version without functions, input length = 4, width = 3, height = 5:

```
Enter the length
4
Enter the width
3
Enter the height
5
The area of the rectangle is 12
The volume of the cuboid is 60
```

Version with functions, with the same input:

```
Enter the length
4
Enter the width
3
Enter the height
5
The area of the rectangle is 12
The volume of the cuboid is 60
```

Another test for the version with functions (length = 7, width = 2, height = 6):

```
Enter the length
7
Enter the width
2
Enter the height
6
The area of the rectangle is 14
The volume of the cuboid is 84
```

| Length | Width | Height | Area (L x W) | Volume (L x W x H) |
|---|---|---|---|---|
| 4 | 3 | 5 | 12 | 60 |
| 7 | 2 | 6 | 14 | 84 |

The results are correct, and they are the same as my own calculation.

#### 2.5.3 Answers to Questions / Reflection Questions

$\color{#0969da}{\textbf{Question 1:}}$ **Run the program CuboidCalculator25 in both the version without functions and the version with functions, using the input length = 4, width = 3, and height = 5. Is the output the same? Describe the execution order in the version with functions, from the moment the program starts until the area of the rectangle and the volume of the cuboid are displayed, including when the calculateArea function is called from inside calculateVolume.**

$\color{#1a7f37}{\textbf{Answer:}}$ Yes, the output is exactly the same in both versions (area 12 and volume 60). Functions do not change the result, only the way the code is organized.

The execution order in the version with functions:

1. The program starts at `main`. Three numbers are read: `length = 4`, `width = 3`, `height = 5`.
2. `main` calls `calculateArea(length, width)`, so `calculateArea(4, 3)` runs. It calculates 4 x 3 = 12 and returns 12.
3. `main` saves the result in `area` and prints `The area of the rectangle is 12`.
4. `main` calls `calculateVolume(height, length, width)`, so `calculateVolume(5, 4, 3)` runs (`height = 5`, `a = 4`, `b = 3`).
5. Inside `calculateVolume`, the call `calculateArea(a, b)` runs, that is `calculateArea(4, 3)`. It returns 12 to `calculateVolume`.
6. `calculateVolume` multiplies 12 x 5 = 60 and returns 60 to `main`.
7. `main` saves the result in `volume` and prints `The volume of the cuboid is 60`. Then the program ends.

$\color{#0969da}{\textbf{Question 2:}}$ **Look at the following program. Without running it, write down the output of the program, then run it to check your answer. Explain the order of function calls that occurs on lines 18 to 21.**

```java
public class FunctionTrace {
    static int multiplyByTwo(int x) {
        return x * 2;
    }

    static int add(int a, int b) {
        return a + b;
    }

    static void display(int n) {
        for (int i = n; i > 0; i -= 2) {
            System.out.print(i + " ");
        }
        System.out.println();
    }

    public static void main(String[] args) {
        int a = multiplyByTwo(3);
        int b = add(a, multiplyByTwo(1));
        display(b);
        display(add(b, -a) + 1);
    }
}
```

$\color{#1a7f37}{\textbf{Answer:}}$ My prediction, step by step:

- `int a = multiplyByTwo(3);` gives `a = 6`.
- `int b = add(a, multiplyByTwo(1));`: first the argument `multiplyByTwo(1)` is calculated (= 2), then `add(6, 2)` gives `b = 8`.
- `display(b);` is `display(8)`. The loop prints `i = 8, 6, 4, 2` (it stops when `i` is 0). The output is `8 6 4 2`.
- `display(add(b, -a) + 1);`: first `add(8, -6)` = 2, then 2 + 1 = 3, so `display(3)` runs. The loop prints `i = 3, 1` (then `i = -1` stops it). The output is `3 1`.

So my prediction is:

```
8 6 4 2 
3 1 
```

I run the program to check:

```
8 6 4 2 
3 1 
```

The result is the same as my prediction. The order of function calls (lines 18 to 21):

1. Line 18: `multiplyByTwo(3)` is called first, and the result 6 is saved in `a`.
2. Line 19: `multiplyByTwo(1)` is called first because it is an argument of `add`. After it returns 2, `add(6, 2)` is called. The result 8 is saved in `b`.
3. Line 20: `display(8)` is called. It prints and returns nothing.
4. Line 21: the call inside is done first: `add(8, -6)` returns 2. Then Java adds 1 to get 3. After that, `display(3)` is called.

The rule: when a function call is used as an argument, it is calculated first (from the inside to the outside), and then the outer function is called with the result.

$\color{#0969da}{\textbf{Question 3:}}$ **The calculateVolume function is declared with the parameter order (int height, int a, int b) and called with calculateVolume(height, length, width). If the call is changed to calculateVolume(length, width, height), is the result different? Why? Give one other example of a function whose result becomes wrong if the order of its arguments is swapped. Can the compiler detect such a mistake? Compare it with the call Menu(true, "Andi") in Experiment 2.**

$\color{#1a7f37}{\textbf{Answer:}}$ After I change the call to `calculateVolume(length, width, height)`, the result is **not different**:

```
Enter the length
4
Enter the width
3
Enter the height
5
The area of the rectangle is 12
The volume of the cuboid is 60
```

The reason: the function calculates `calculateArea(a, b) * height`, which is a multiplication of three numbers. With the new order, the values are `height = 4`, `a = 3`, `b = 5`, so the function calculates 3 x 5 x 4 = 60. Multiplication does not care about the order, so the result is the same. I also tested 7, 2, 6, and the volume is still 84.

But this is only a lucky case. A function whose result becomes wrong when the arguments are swapped, for example subtraction:

```java
static int subtract(int a, int b) {
    return a - b;
}
```

```
subtract(10, 3) = 7
subtract(3, 10) = -7
```

Other examples are division, or a function like `calculateDiscount(price, percent)`.

Can the compiler detect it? Not when the swapped arguments have the same type. In `calculateVolume(int, int, int)` and `subtract(int, int)`, all values are `int`, so a swapped call is still valid for the compiler, and it does not show any error. The programmer must check the order by himself. For `Menu(true, "Andi")` in Experiment 2, the compiler **can** detect the mistake, because the types are different (`boolean` is given to a `String` parameter), and it shows the error `boolean cannot be converted to String`.

> [!IMPORTANT]
> The compiler checks the type of arguments, but not their meaning. When a function has several parameters of the same type, the parameter names and the order must be checked carefully.

$\color{#0969da}{\textbf{Question 4:}}$ **Add the function calculateCuboidSurfaceArea(int length, int width, int height) that makes use of the calculateArea function. Then use the program to calculate the surface area and volume of 3 cuboids of different sizes. Compare it with doing the same thing in the version without functions: which version has more concise code and is easier to fix if a formula is wrong? Explain why.**

$\color{#1a7f37}{\textbf{Answer:}}$ The surface area of a cuboid is 2 x (length x width + length x height + width x height). The function uses `calculateArea` for the three faces:

```java
static int calculateCuboidSurfaceArea(int length, int width, int height) {
    return 2 * (calculateArea(length, width)
            + calculateArea(length, height)
            + calculateArea(width, height));
}
```

The `main` function reads 3 cuboids with a loop and calls both functions:

```java
for (int i = 1; i <= 3; i++) {
    System.out.println("Cuboid " + i);
    System.out.print("Enter the length: ");
    int length = input.nextInt();
    System.out.print("Enter the width: ");
    int width = input.nextInt();
    System.out.print("Enter the height: ");
    int height = input.nextInt();

    System.out.println("Surface area: " + calculateCuboidSurfaceArea(length, width, height));
    System.out.println("Volume      : " + calculateVolume(height, length, width));
    System.out.println();
}
```

```
Cuboid 1
Enter the length: 4
Enter the width: 3
Enter the height: 5
Surface area: 94
Volume      : 60

Cuboid 2
Enter the length: 2
Enter the width: 2
Enter the height: 2
Surface area: 24
Volume      : 8

Cuboid 3
Enter the length: 10
Enter the width: 5
Enter the height: 2
Surface area: 160
Volume      : 100
```

| Cuboid | Length x Width x Height | Surface area | Volume |
|---|---|---|---|
| 1 | 4 x 3 x 5 | 2 x (12 + 20 + 15) = 94 | 60 |
| 2 | 2 x 2 x 2 | 2 x (4 + 4 + 4) = 24 | 8 |
| 3 | 10 x 5 x 2 | 2 x (50 + 20 + 10) = 160 | 100 |

The version **with functions** is more concise and easier to fix. In the version without functions, the formulas must be written again for every cuboid (for 3 cuboids, the formulas are repeated 3 times, with 3 area calculations in each surface area). If one formula is wrong, we must find and fix every copy, and it is easy to miss one. With functions, every formula is written one time, and every cuboid only calls the function. If a formula is wrong, we fix it in one place and all the calls are fixed. The functions also have clear names, and a function like `calculateCuboidSurfaceArea` can reuse `calculateArea`.

---

## 3. ASSIGNMENT

> [!NOTE]
> The programs in this section read decimal numbers with a dot (for example `12.5`). They use `Locale.US` so the input and output are the same on every computer. Without it, a computer with Indonesian regional settings would expect a comma (`12,5`).

### 3.1 Assignment 1: Solid Geometry Program

My attendance number is 25, which is odd. So I make the class `CylinderCone25` with the functions for the circle, the cylinder, and the cone. The `main` function shows a menu again and again until the user chooses 0.

#### 3.1.1 Program Code Java

File name: `CylinderCone25.java`

```java
package Jobsheet12;
import java.util.Locale;
import java.util.Scanner;

public class CylinderCone25 {
    static double circleArea(double r) {
        return Math.PI * r * r;
    }

    static double cylinderVolume(double r, double h) {
        return circleArea(r) * h;
    }

    static double cylinderSurfaceArea(double r, double h) {
        return 2 * circleArea(r) + 2 * Math.PI * r * h;
    }

    static double coneVolume(double r, double h) {
        return cylinderVolume(r, h) / 3;
    }

    // Reads a number and asks again until it is greater than 0
    static double readPositive(Scanner sc, String label) {
        double value;
        do {
            System.out.print("Enter the " + label + ": ");
            value = sc.nextDouble();
            if (value <= 0) {
                System.out.println("The value must be greater than 0.");
            }
        } while (value <= 0);
        return value;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        sc.useLocale(Locale.US);
        int choice;

        do {
            System.out.println();
            System.out.println("===== SOLID GEOMETRY =====");
            System.out.println("1. Circle area");
            System.out.println("2. Cylinder volume");
            System.out.println("3. Cylinder surface area");
            System.out.println("4. Cone volume");
            System.out.println("0. Exit");
            System.out.print("Choose: ");
            choice = sc.nextInt();

            if (choice >= 1 && choice <= 4) {
                double r = readPositive(sc, "radius (r)");
                if (choice == 1) {
                    System.out.printf(Locale.US, "Circle area = %.2f%n", circleArea(r));
                } else {
                    double h = readPositive(sc, "height (h)");
                    if (choice == 2) {
                        System.out.printf(Locale.US, "Cylinder volume = %.2f%n", cylinderVolume(r, h));
                    } else if (choice == 3) {
                        System.out.printf(Locale.US, "Cylinder surface area = %.2f%n", cylinderSurfaceArea(r, h));
                    } else {
                        System.out.printf(Locale.US, "Cone volume = %.2f%n", coneVolume(r, h));
                    }
                }
            } else if (choice != 0) {
                System.out.println("Invalid choice. Please try again.");
            }
        } while (choice != 0);

        System.out.println("Thank you!");
        sc.close();
    }
}
```

How the functions call each other:

| Function | Formula | Calls |
|---|---|---|
| `circleArea(r)` | pi x r x r | - |
| `cylinderVolume(r, h)` | circle area x h | `circleArea` |
| `cylinderSurfaceArea(r, h)` | 2 x circle area + 2 x pi x r x h | `circleArea` |
| `coneVolume(r, h)` | cylinder volume / 3 | `cylinderVolume`, which calls `circleArea` |

So `coneVolume` calls `cylinderVolume`, and `cylinderVolume` calls `circleArea`. The division by 3 uses `/ 3` on a `double`, so the result keeps the decimal part. The helper function `readPositive` asks again when the radius or height is 0 or negative.

#### 3.1.2 Execution Result / Screenshot Output

The menu is shortened to `...` after the first time. The test uses a circle with r = 7, a cylinder with r = 7 and h = 10, and a cone with r = 3 and h = 4 (with a wrong radius -2 first):

```
===== SOLID GEOMETRY =====
1. Circle area
2. Cylinder volume
3. Cylinder surface area
4. Cone volume
0. Exit
Choose: 1
Enter the radius (r): 7
Circle area = 153.94

...
Choose: 2
Enter the radius (r): 7
Enter the height (h): 10
Cylinder volume = 1539.38

...
Choose: 3
Enter the radius (r): 7
Enter the height (h): 10
Cylinder surface area = 747.70

...
Choose: 4
Enter the radius (r): -2
The value must be greater than 0.
Enter the radius (r): 3
Enter the height (h): 4
Cone volume = 37.70

...
Choose: 9
Invalid choice. Please try again.

...
Choose: 0
Thank you!
```

Checking the results by hand:

| Calculation | Result |
|---|---|
| Circle, r = 7: 3.14159 x 49 | 153.94 |
| Cylinder volume, r = 7, h = 10: 153.94 x 10 | 1539.38 |
| Cylinder surface area: 2 x 153.94 + 2 x 3.14159 x 7 x 10 = 307.88 + 439.82 | 747.70 |
| Cone volume, r = 3, h = 4: (3.14159 x 9 x 4) / 3 | 37.70 |

---

### 3.2 Assignment 2: Waste Bank

A waste bank records the weight of waste deposits (in kg) from N customers. The program has the functions `inputDeposits`, `displayDeposits`, `totalDeposits`, `calculateBalance`, and `topDepositor`.

#### 3.2.1 Program Code Java

File name: `WasteBank25.java`

```java
package Jobsheet12;
import java.util.Locale;
import java.util.Scanner;

public class WasteBank25 {
    static Scanner sc = new Scanner(System.in);

    static double[] inputDeposits(int n) {
        double[] deposits = new double[n];
        for (int i = 0; i < n; i++) {
            System.out.print("Deposit weight of customer " + (i + 1) + " (kg): ");
            deposits[i] = sc.nextDouble();
        }
        return deposits;
    }

    static void displayDeposits(double[] deposits) {
        for (int i = 0; i < deposits.length; i++) {
            System.out.printf(Locale.US, "Customer %d: %.2f kg%n", (i + 1), deposits[i]);
        }
    }

    static double totalDeposits(double[] deposits) {
        double total = 0;
        for (double weight : deposits) {
            total += weight;
        }
        return total;
    }

    static double calculateBalance(double weight, double pricePerKg) {
        return weight * pricePerKg;
    }

    static int topDepositor(double[] deposits) {
        int top = 0;
        for (int i = 1; i < deposits.length; i++) {
            if (deposits[i] > deposits[top]) {
                top = i;
            }
        }
        return top;
    }

    public static void main(String[] args) {
        sc.useLocale(Locale.US);
        final double PRICE_PER_KG = 3000;

        System.out.print("Enter the number of customers: ");
        int n = sc.nextInt();

        if (n < 1) {
            System.out.println("The number of customers must be at least 1.");
        } else {
            double[] deposits = inputDeposits(n);

            System.out.println();
            System.out.println("===== DEPOSIT DATA =====");
            displayDeposits(deposits);

            System.out.println();
            System.out.println("===== BALANCE (Rp3,000 per kg) =====");
            for (int i = 0; i < deposits.length; i++) {
                System.out.printf(Locale.US, "Customer %d: Rp%,.2f%n", (i + 1),
                        calculateBalance(deposits[i], PRICE_PER_KG));
            }

            System.out.println();
            System.out.printf(Locale.US, "Total deposit weight: %.2f kg%n", totalDeposits(deposits));
            int top = topDepositor(deposits);
            System.out.printf(Locale.US, "Top depositor: Customer %d (%.2f kg)%n", (top + 1), deposits[top]);
        }
        sc.close();
    }
}
```

Notes about the program:

- `inputDeposits(n)` makes a `double[]` array of size `n`, fills it from the keyboard, and returns it.
- A function that receives an array can read the array. `displayDeposits`, `totalDeposits`, and `topDepositor` all receive the array as their parameter.
- `topDepositor` returns the **index** of the largest deposit. The program shows `top + 1` because the customer number starts from 1.
- The Scanner is a class variable (`static Scanner sc`), so all the functions use the same Scanner.
- The price of Rp3,000 per kg is written one time as the constant `PRICE_PER_KG`, and it is passed to `calculateBalance`.

#### 3.2.2 Execution Result / Screenshot Output

```
Enter the number of customers: 4
Deposit weight of customer 1 (kg): 12.5
Deposit weight of customer 2 (kg): 8
Deposit weight of customer 3 (kg): 20.25
Deposit weight of customer 4 (kg): 15

===== DEPOSIT DATA =====
Customer 1: 12.50 kg
Customer 2: 8.00 kg
Customer 3: 20.25 kg
Customer 4: 15.00 kg

===== BALANCE (Rp3,000 per kg) =====
Customer 1: Rp37,500.00
Customer 2: Rp24,000.00
Customer 3: Rp60,750.00
Customer 4: Rp45,000.00

Total deposit weight: 55.75 kg
Top depositor: Customer 3 (20.25 kg)
```

Checking: the total is 12.5 + 8 + 20.25 + 15 = 55.75 kg. Customer 3 has the largest deposit (20.25 kg), so the balance is 20.25 x 3,000 = Rp60,750.

Test with an invalid number of customers:

```
Enter the number of customers: 0
The number of customers must be at least 1.
```

---

### 3.3 Assignment 3: Laundry Summary

Mr. Rudi's laundry has 4 services and 6 days of data. The program uses a 2-dimensional array `data[service][day]`, and 1-dimensional arrays for the service names, the prices per kg, and the day names.

#### 3.3.1 Part (a): Program Code Java

File name: `LaundrySummary25.java`

```java
package Jobsheet12;
import java.util.Scanner;

public class LaundrySummary25 {
    static Scanner sc = new Scanner(System.in);

    // Reads the laundry weight (kg) of every service for every day
    static int[][] inputData(String[] services, String[] days) {
        int[][] data = new int[services.length][days.length];
        for (int i = 0; i < services.length; i++) {
            for (int j = 0; j < days.length; j++) {
                System.out.print(services[i] + " - " + days[j] + " (kg): ");
                data[i][j] = sc.nextInt();
            }
        }
        return data;
    }

    static void displayTable(String[] services, int[] prices, String[] days, int[][] data) {
        System.out.printf("%-14s%-10s", "Service", "Price/kg");
        for (String day : days) {
            System.out.printf("%7s", day);
        }
        System.out.printf("%8s%n", "Total");

        for (int i = 0; i < services.length; i++) {
            System.out.printf("%-14s%-10d", services[i], prices[i]);
            for (int j = 0; j < days.length; j++) {
                System.out.printf("%7d", data[i][j]);
            }
            System.out.printf("%8d%n", totalPerService(data, i));
        }
    }

    static int totalPerService(int[][] data, int serviceIndex) {
        int total = 0;
        for (int j = 0; j < data[serviceIndex].length; j++) {
            total += data[serviceIndex][j];
        }
        return total;
    }

    static void displayTopService(String[] services, int[][] data) {
        int top = 0;
        for (int i = 1; i < services.length; i++) {
            if (totalPerService(data, i) > totalPerService(data, top)) {
                top = i;
            }
        }
        System.out.println("Service with the highest total weight: " + services[top]
                + " (" + totalPerService(data, top) + " kg)");
    }

    static int totalPerDay(int[][] data, int dayIndex) {
        int total = 0;
        for (int i = 0; i < data.length; i++) {
            total += data[i][dayIndex];
        }
        return total;
    }

    static int busiestDay(int[][] data) {
        int busiest = 0;
        for (int j = 1; j < data[0].length; j++) {
            if (totalPerDay(data, j) > totalPerDay(data, busiest)) {
                busiest = j;
            }
        }
        return busiest;
    }

    static void displayIncome(String[] services, int[] prices, int[][] data) {
        int totalIncome = 0;
        for (int i = 0; i < services.length; i++) {
            int income = totalPerService(data, i) * prices[i];
            System.out.printf("%-14s Rp%,d%n", services[i], income);
            totalIncome += income;
        }
        System.out.printf("%-14s Rp%,d%n", "TOTAL INCOME", totalIncome);
    }

    public static void main(String[] args) {
        String[] services = {"Wash & Dry", "Wash & Iron", "Iron Only", "Express"};
        int[] prices = {6000, 8000, 5000, 12000};
        String[] days = {"Mon", "Tue", "Wed", "Thu", "Fri", "Sat"};

        int[][] data = inputData(services, days);

        System.out.println();
        System.out.println("===== LAUNDRY WEIGHT (kg) =====");
        displayTable(services, prices, days, data);

        System.out.println();
        displayTopService(services, data);

        int busiest = busiestDay(data);
        System.out.println("Busiest day: " + days[busiest]
                + " (" + totalPerDay(data, busiest) + " kg)");

        System.out.println();
        System.out.println("===== INCOME =====");
        displayIncome(services, prices, data);
    }
}
```

The functions in this program:

| Function | Job |
|---|---|
| `inputData` | Reads the weight of every service for every day (nested loops) and returns the 2D array. |
| `displayTable` | Shows all the data in a table, with the total of each service. |
| `totalPerService(data, serviceIndex)` | Returns the total weight of one service (the sum of one row). |
| `displayTopService` | Finds and shows the service with the highest total (it calls `totalPerService`). |
| `totalPerDay(data, dayIndex)` | Returns the total weight of one day (the sum of one column). |
| `busiestDay(data)` | Returns the index of the day with the largest total (it calls `totalPerDay`). |
| `displayIncome` | Shows the income of each service (total weight x price) and the total income. |

> [!TIP]
> In a 2D array `data[i][j]`, `i` is the row (service) and `j` is the column (day). The sum of one row gives the total per service, and the sum of one column gives the total per day. The functions use `data.length` and `data[0].length`, not fixed numbers, so they also work for any size of table.

#### 3.3.2 Part (a): Execution Result / Screenshot Output

I enter the data from Mr. Rudi's table (24 numbers):

```
Wash & Dry - Mon (kg): 12
Wash & Dry - Tue (kg): 15
Wash & Dry - Wed (kg): 10
Wash & Dry - Thu (kg): 18
Wash & Dry - Fri (kg): 20
Wash & Dry - Sat (kg): 25
Wash & Iron - Mon (kg): 20
Wash & Iron - Tue (kg): 18
Wash & Iron - Wed (kg): 22
Wash & Iron - Thu (kg): 15
Wash & Iron - Fri (kg): 30
Wash & Iron - Sat (kg): 35
Iron Only - Mon (kg): 8
Iron Only - Tue (kg): 5
Iron Only - Wed (kg): 10
Iron Only - Thu (kg): 7
Iron Only - Fri (kg): 6
Iron Only - Sat (kg): 12
Express - Mon (kg): 3
Express - Tue (kg): 6
Express - Wed (kg): 2
Express - Thu (kg): 5
Express - Fri (kg): 8
Express - Sat (kg): 10

===== LAUNDRY WEIGHT (kg) =====
Service       Price/kg      Mon    Tue    Wed    Thu    Fri    Sat   Total
Wash & Dry    6000           12     15     10     18     20     25     100
Wash & Iron   8000           20     18     22     15     30     35     140
Iron Only     5000            8      5     10      7      6     12      48
Express       12000           3      6      2      5      8     10      34

Service with the highest total weight: Wash & Iron (140 kg)
Busiest day: Sat (82 kg)

===== INCOME =====
Wash & Dry     Rp600,000
Wash & Iron    Rp1,120,000
Iron Only      Rp240,000
Express        Rp408,000
TOTAL INCOME   Rp2,368,000
```

Checking by hand:

| Service | Total weight | Price/kg | Income |
|---|---|---|---|
| Wash & Dry | 12 + 15 + 10 + 18 + 20 + 25 = 100 kg | 6,000 | Rp600,000 |
| Wash & Iron | 20 + 18 + 22 + 15 + 30 + 35 = 140 kg | 8,000 | Rp1,120,000 |
| Iron Only | 8 + 5 + 10 + 7 + 6 + 12 = 48 kg | 5,000 | Rp240,000 |
| Express | 3 + 6 + 2 + 5 + 8 + 10 = 34 kg | 12,000 | Rp408,000 |
| **Total** | | | **Rp2,368,000** |

The total weight per day: Mon 43, Tue 44, Wed 44, Thu 45, Fri 64, Sat 82. So Saturday is the busiest day (82 kg).

#### 3.3.3 Part (b): Program Code Java

For part (b), the number of services and the number of days are read from the user. The service name and the price are also read for each service, and the days are named `Day 1`, `Day 2`, and so on. The seven functions from part (a) are copied without any change, because they already use `.length`. Only the `main` function is changed, so it makes the arrays with the size from the user.

File name: `LaundrySummaryDynamic25.java`

```java
package Jobsheet12;
import java.util.Scanner;

public class LaundrySummaryDynamic25 {
    static Scanner sc = new Scanner(System.in);

    // Reads the laundry weight (kg) of every service for every day
    static int[][] inputData(String[] services, String[] days) {
        int[][] data = new int[services.length][days.length];
        for (int i = 0; i < services.length; i++) {
            for (int j = 0; j < days.length; j++) {
                System.out.print(services[i] + " - " + days[j] + " (kg): ");
                data[i][j] = sc.nextInt();
            }
        }
        return data;
    }

    static void displayTable(String[] services, int[] prices, String[] days, int[][] data) {
        System.out.printf("%-14s%-10s", "Service", "Price/kg");
        for (String day : days) {
            System.out.printf("%7s", day);
        }
        System.out.printf("%8s%n", "Total");

        for (int i = 0; i < services.length; i++) {
            System.out.printf("%-14s%-10d", services[i], prices[i]);
            for (int j = 0; j < days.length; j++) {
                System.out.printf("%7d", data[i][j]);
            }
            System.out.printf("%8d%n", totalPerService(data, i));
        }
    }

    static int totalPerService(int[][] data, int serviceIndex) {
        int total = 0;
        for (int j = 0; j < data[serviceIndex].length; j++) {
            total += data[serviceIndex][j];
        }
        return total;
    }

    static void displayTopService(String[] services, int[][] data) {
        int top = 0;
        for (int i = 1; i < services.length; i++) {
            if (totalPerService(data, i) > totalPerService(data, top)) {
                top = i;
            }
        }
        System.out.println("Service with the highest total weight: " + services[top]
                + " (" + totalPerService(data, top) + " kg)");
    }

    static int totalPerDay(int[][] data, int dayIndex) {
        int total = 0;
        for (int i = 0; i < data.length; i++) {
            total += data[i][dayIndex];
        }
        return total;
    }

    static int busiestDay(int[][] data) {
        int busiest = 0;
        for (int j = 1; j < data[0].length; j++) {
            if (totalPerDay(data, j) > totalPerDay(data, busiest)) {
                busiest = j;
            }
        }
        return busiest;
    }

    static void displayIncome(String[] services, int[] prices, int[][] data) {
        int totalIncome = 0;
        for (int i = 0; i < services.length; i++) {
            int income = totalPerService(data, i) * prices[i];
            System.out.printf("%-14s Rp%,d%n", services[i], income);
            totalIncome += income;
        }
        System.out.printf("%-14s Rp%,d%n", "TOTAL INCOME", totalIncome);
    }

    public static void main(String[] args) {
        System.out.print("Enter the number of services: ");
        int numServices = sc.nextInt();
        System.out.print("Enter the number of days: ");
        int numDays = sc.nextInt();

        if (numServices < 1 || numDays < 1) {
            System.out.println("The number of services and days must be at least 1.");
            return;
        }

        String[] services = new String[numServices];
        int[] prices = new int[numServices];
        sc.nextLine();
        for (int i = 0; i < numServices; i++) {
            System.out.print("Name of service " + (i + 1) + ": ");
            services[i] = sc.nextLine();
            System.out.print("Price per kg of " + services[i] + ": ");
            prices[i] = sc.nextInt();
            sc.nextLine();
        }

        String[] days = new String[numDays];
        for (int j = 0; j < numDays; j++) {
            days[j] = "Day " + (j + 1);
        }

        int[][] data = inputData(services, days);

        System.out.println();
        System.out.println("===== LAUNDRY WEIGHT (kg) =====");
        displayTable(services, prices, days, data);

        System.out.println();
        displayTopService(services, data);

        int busiest = busiestDay(data);
        System.out.println("Busiest day: " + days[busiest]
                + " (" + totalPerDay(data, busiest) + " kg)");

        System.out.println();
        System.out.println("===== INCOME =====");
        displayIncome(services, prices, data);
    }
}
```

After `nextInt()`, the program calls `sc.nextLine()` to remove the end of the line. Without it, the next `nextLine()` for the service name would read an empty line.

#### 3.3.4 Part (b): Execution Result / Screenshot Output

I test with 2 services and 3 days:

```
Enter the number of services: 2
Enter the number of days: 3
Name of service 1: Wash
Price per kg of Wash: 5000
Name of service 2: Iron
Price per kg of Iron: 4000
Wash - Day 1 (kg): 10
Wash - Day 2 (kg): 20
Wash - Day 3 (kg): 30
Iron - Day 1 (kg): 5
Iron - Day 2 (kg): 15
Iron - Day 3 (kg): 25

===== LAUNDRY WEIGHT (kg) =====
Service       Price/kg    Day 1  Day 2  Day 3   Total
Wash          5000           10     20     30      60
Iron          4000            5     15     25      45

Service with the highest total weight: Wash (60 kg)
Busiest day: Day 3 (55 kg)

===== INCOME =====
Wash           Rp300,000
Iron           Rp180,000
TOTAL INCOME   Rp480,000
```

Checking: Wash is 10 + 20 + 30 = 60 kg x 5,000 = Rp300,000, and Iron is 5 + 15 + 25 = 45 kg x 4,000 = Rp180,000. The total income is Rp480,000. The totals per day are 15, 35, and 55 kg, so Day 3 is the busiest. The program works correctly with a different number of services and days.

---

## 4. CONCLUSION

From this practicum, I learn that a function is a block of code with a name that can be called many times. A `static` function can be called directly from `main`, and the order of the functions in the file does not matter, because the program always starts from `main`. A function without `static` needs an object, so calling it from `main` gives an error.

Parameters are the variables in the function declaration, and arguments are the real values in the call. The arguments must match the parameters in number, order, and type. Java passes a copy of the argument, so changing a parameter inside the function does not change the variable in the caller. A function with a return type must return a value on every path (or the compiler shows `missing return statement`), but the caller can ignore the value. A varargs parameter (`Type...`) lets a function receive any number of arguments as an array, and it must be the last parameter, with only one varargs in a function.

Compared to a program without functions, a program with functions is shorter, has no repeated code, and is easier to fix, because every formula is written in one place. Functions can call other functions, as in `calculateVolume` that calls `calculateArea`, and `coneVolume` that calls `cylinderVolume`. Functions can also receive and return arrays, as in the waste bank and laundry programs.
