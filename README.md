<div align="center">

# 🍔 Food Ordering System in C++

**A console point-of-sale app for a burger restaurant: take orders, print an invoice, and generate end-of-day sales reports.**

![C++](https://img.shields.io/badge/C%2B%2B-17-00599C?logo=cplusplus&logoColor=white)
![Platform](https://img.shields.io/badge/interface-console-4D4D4D)
![Type](https://img.shields.io/badge/type-university%20project-blue)
![Course](https://img.shields.io/badge/course-Principles%20of%20Programming-orange)

</div>

---

## 🖥️ Demo

This is **real output** captured by compiling `Project_POP.cpp` with g++ and feeding it a scripted session: one order of 2x *Animal Style* beef burgers with an Egg add-on, plus a Lemonade, paid with RM100.

```text
Total price : RM39.96.
Enter payment : RM

                                                        KGB
                                                KGB Holding Sdh Bhd
                                                    1092679-U
                                             The Courtyard by KGB
                                         GP1-03 Level 3 , Tamarind Square,
                                           Persiaran Multimedia , Cyberjaya ,
                                                    63000,Selangor
---------------------------------------------------------------------------------------------------------------------
                                                         INVOICE
---------------------------------------------------------------------------------------------------------------------
Date        : 27/10/126   18:15 PM
Staff: Juita Eiysah
Order ID: 41
---------------------------------------------------------------------------------------------------------------------
Item                                                             Qty           Unit P. (RM)          Price(RM)
---------------------------------------------------------------------------------------------------------------------
Animal Style                                                      2                 14.90               29.80
Egg                                                               1                 2.00               2.00
Lemonade                                                          1                 5.90               5.90
---------------------------------------------------------------------------------------------------------------------
                                                                              Subtotal                           37.70
                                                                              6% Service Tax                     2.26
                                                                              Total                              39.96
                                                                              CASH                               100.00
                                                                              Change                             60.04

```

Then, back at the main menu, **Generate reports → Total sales for the day**:

```text
Total Summary Sales : RM39.96
```

<details>
<summary><b>Show the full interactive session (every prompt, from main menu to bill)</b></summary>

> The program clears the terminal (ANSI escape) before each prompt, so on a real terminal you only ever see one screen at a time. The clear points are marked below.

```text

MAIN MENU
1. Receive order from the customer
2. Generate reports
3. Exit the program

Enter Choice

──────────── (screen clears) ────────────

WELCOME TO KGB
My name is Juita Eiysah
__________________________________________________________________________________________
Category

1. Food
2. Drinks

Insert category code (1-2):

──────────── (screen clears) ────────────
________________________________

Food

1. Burger
2. Sides

Enter food code(1-2):

──────────── (screen clears) ────────────

Make it a set meal? (1-Yes, 2-No)

──────────── (screen clears) ────────────
________________________________

Burger

1. Beef
2. Chicken
3. Vegetarian

Insert burger code(1-3):

──────────── (screen clears) ────────────
________________________________

Beef burger

Item                                                 Price(RM)

1. The Shack                                           12.90
2. Animal Style                                        14.90
3. Double Animal                                       19.90
4. KGB Spiked                                          15.90
5. Tornado                                             15.90
6. Bash                                                18.90
7. Bella Bomb Tower                                    21.90
8. Sacre Bleu!                                         18.90
9. Truffle & Swish Mushroom                            20.90
10. Bobcat                                             15.90

Enter Beef burger code (1-10):

──────────── (screen clears) ────────────

Enter quantity

──────────── (screen clears) ────────────

Add-Ons to burger?(Yes - 1/No - 2)

──────────── (screen clears) ────────────
----------------------------------------------------------------------------------------------------
Adds - Ons
1.  Egg                           RM2.00
2.  Chicken Ham                   RM2.00
3.  Caramelized onion             RM2.50
4.  Sliced cheese                 RM2.50
5.  Avocado                       RM3.00
6.  Bun                           RM3.00
7.  Blue cheese                   RM3.00
8.  Beef bacon                    RM3.50
9.  Bacon jam relish              RM3.50
10. Portobello mushroom           RM4.00
11. Grilled chicken               RM6.00
12. Fried chicken                 RM6.50
13. Smashed beef                  RM7.00

Add-Ons for Burger 1?(1-Yes/2-No)

──────────── (screen clears) ────────────

Enter Add-Ons code between 1-13

──────────── (screen clears) ────────────

Add more add-ons for burger 1? (1-Yes/2-No)

──────────── (screen clears) ────────────

Add-Ons for Burger 2?(1-Yes/2-No)

──────────── (screen clears) ────────────

Add more order? (Yes-1/No-2)

──────────── (screen clears) ────────────

WELCOME TO KGB
My name is Juita Eiysah
__________________________________________________________________________________________
Category

1. Food
2. Drinks

Insert category code (1-2):

──────────── (screen clears) ────────────
________________________________

Drinks

1. Others
2. Milkshakes
________________________________

Enter drinks code(1-2):

──────────── (screen clears) ────────────
Other drinks

Item                                                     Price(RM)

1. Lemonade                                           5.90
2. Ice mango tea                                      5.90
3. Honey lemon                                        5.90
4. Ice lemon tea                                      5.90
5. Ice lavender tea                                   6.90
6. Stawberry lemonade                                 6.90
7. Root beer float                                    6.90
8. Coke float                                         6.90

Enter the drink's code(1-8):

──────────── (screen clears) ────────────

Enter quantity

──────────── (screen clears) ────────────

Add more order? (Yes-1/No-2)

──────────── (screen clears) ────────────
Total price : RM39.96.
Enter payment : RM

                                                        KGB
                                                KGB Holding Sdh Bhd
                                                    1092679-U
                                             The Courtyard by KGB
                                         GP1-03 Level 3 , Tamarind Square,
                                           Persiaran Multimedia , Cyberjaya ,
                                                    63000,Selangor
---------------------------------------------------------------------------------------------------------------------
                                                         INVOICE
---------------------------------------------------------------------------------------------------------------------
Date        : 27/10/126   18:15 PM
Staff: Juita Eiysah
Order ID: 41
---------------------------------------------------------------------------------------------------------------------
Item                                                             Qty           Unit P. (RM)          Price(RM)
---------------------------------------------------------------------------------------------------------------------
Animal Style                                                      2                 14.90               29.80
Egg                                                               1                 2.00               2.00
Lemonade                                                          1                 5.90               5.90
---------------------------------------------------------------------------------------------------------------------
                                                                              Subtotal                           37.70
                                                                              6% Service Tax                     2.26
                                                                              Total                              39.96
                                                                              CASH                               100.00
                                                                              Change                             60.04

MAIN MENU
1. Receive order from the customer
2. Generate reports
3. Exit the program

Enter Choice

──────────── (screen clears) ────────────

GENERATE REPORTS

1. Quantity sold for each product for the day
2. Total sales for the day
3. Ranking of the most ordered product for the day
4. Return to Main Menu

Enter Choice

──────────── (screen clears) ────────────

Total Summary Sales : RM39.96

GENERATE REPORTS

1. Quantity sold for each product for the day
2. Total sales for the day
3. Ranking of the most ordered product for the day
4. Return to Main Menu

Enter Choice

──────────── (screen clears) ────────────

MAIN MENU
1. Receive order from the customer
2. Generate reports
3. Exit the program

Enter Choice

──────────── (screen clears) ────────────
```

</details>

> The staff name on the receipt and the date/time depend on when you run it (see [Notes](#-notes)).

---

## ✨ Features

- **Interactive main menu**: receive a customer order, generate reports, or exit.
- **Burger menu** with Beef (10), Chicken (8) and Vegetarian (2) options.
- **Set meals**: any burger plus a choice of fries (4) and a beverage (4) for an extra RM5.90.
- **Burger add-ons**: 13 add-ons (egg, cheese, avocado, bacon, ...), chosen per burger.
- **Sides** (11 items) and **Drinks**: 8 other drinks and 3 milkshakes.
- **Multi-item orders**: keep adding categories until the customer is done.
- **Input validation** for menu choices, quantities and payment (rejects non-numbers, out-of-range codes and insufficient payment).
- **Invoice / receipt** with subtotal, 6% service tax, total, cash paid and change.
- **Staff-on-duty greeting** that depends on the time of day.
- **End-of-day reports**:
  1. Quantity sold for each product
  2. Total sales for the day
  3. Ranking of the most ordered products

## 🛠️ Compile & Run

You need a C++ compiler such as g++ (MinGW/MSYS2 on Windows, or any Linux/macOS toolchain) or MSVC.

```bash
# g++
g++ -std=c++17 -include limits -o food_ordering Project_POP.cpp
./food_ordering        # on Windows: food_ordering.exe
```

The source uses `std::numeric_limits` without `#include <limits>` (which MSVC tolerates), so recent g++ versions need the `-include limits` flag shown above. Alternatively, add `#include<limits>` near the other includes. On Windows, use a terminal that supports ANSI escapes (Windows Terminal) so the screen-clearing works properly.

Or open `Project_POP.cpp` in Visual Studio and run it as a console project.

## 📄 Project Report

The full write-up for this project is in the repository:
[PRINCIPLE OF PROGRAMMING REPORT GROUP 1 SECTION 3.pdf](<./PRINCIPLE%20OF%20PROGRAMMING%20REPORT%20GROUP%201%20SECTION%203.pdf>)

## 📝 Notes

- The invoice date is printed from raw `tm` values, so the month is zero-based and the year is years-since-1900 (the demo above shows `27/10/126`). This is how the original code behaves and has been left unchanged.
- The staff name is derived from the hour at which the program starts.

## 🎓 About

A group assignment for the *Principles of Programming* course (Section 3, Group 1). Authors are listed in the header comment of `Project_POP.cpp`.
