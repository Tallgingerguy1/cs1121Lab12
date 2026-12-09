**Lab 12 \- Part 1: Our Team’s Favorite Lab**

Lab 6: Objectively Capitalist  
In this lab, we looked at declaring objects with properties and methods and learned how to use private and public scopes for encapsulation using real-world interactions through programming. We were given a file to run a cash register for problem 1, and we were given several different files that ran a digital vending machine, including classes for each drink, the class for the vending machine itself, and the main class for running the program for problem 2\. The first problem had us looking at basic object use in java and editing it to build our understanding on a basic level. The second problem had us look at a more complicated scenario that introduced us to objects and public/private scopes through a real-world application. The goal of the lab was not to make entirely new code, but to learn to understand code that was given to us as well as learn to customize it.

**Charlie Kufahl**  
What made me enjoy “Lab 6: Objectively Capitalist,” the most out of all of CS1121’s Labs is its real-world application, high customizability, and multiple project files. In specific the idea of applying a real world mechanism like a vending machine into a program made it much easier to understand and think out when writing the pseudo code. With other labs, it was often hard to visualize what the actual objective was and what specific objects did. However personally, this was not the case for Lab 6 due to it being directly correlated to a real world device, and led to much deeper understanding of the program itself, rather than just typing in the code and not understanding it.   
	Apart from its real-world applicability, Lab 6 also stood out to me because of how we were expected to modify it. With the two objectives of the lab being to change the code to add not only a new drink class, but also a more nuanced refund mechanic to the virtual vending machine, it made the work of this lab feel much more creative. Along with the added aspect of creativity in the lab, it also felt cleaner to work with multiple class files that work consecutively with each other rather than just one class that had all of the code, which is all we have had experience with prior to Lab 6\. 

I enjoyed this lab because it offered a relatively complicated program with new concepts that, as a lab, made it easier for me to understand. Specifically, the idea of creating several files to represent different drinks and the vending machine would have been completely foreign to me. However, having the code, being able to look at errors, and experiment with it helped me to gain a better understanding of the topics at hand.  
Additionally, I thought that this lab gave good real world applications. While the programming could be significantly simpler or more complicated in reality, the program we were given helped me to think about simpler things in a programming mindset. I find this helpful because programming is not always easy to understand, so using simpler concepts that could occur in real life makes learning programming easier.  
	

**Lab 6 Copied**

## **Introduction**

This lab will help you familiarize yourself with the idea of Object Oriented Programming.

Lab Files:

* [Week7Lab.pdf](https://mtu.instructure.com/courses/1620772/files/135680455?wrap=1)[Download Week7Lab.pdf](https://mtu.instructure.com/courses/1620772/files/135680455/download?download_frd=1)  
* [Week7LabReport.docx](https://mtu.instructure.com/courses/1620772/files/135680456?wrap=1)[Download Week7LabReport.docx](https://mtu.instructure.com/courses/1620772/files/135680456/download?download_frd=1)  
* [CashRegister.java](https://mtu.instructure.com/courses/1620772/files/135680458?wrap=1)[Download CashRegister.java](https://mtu.instructure.com/courses/1620772/files/135680458/download?download_frd=1)  
* [Coke.java](https://mtu.instructure.com/courses/1620772/files/135680459?wrap=1)[Download Coke.java](https://mtu.instructure.com/courses/1620772/files/135680459/download?download_frd=1)  
* [DrPepper.java](https://mtu.instructure.com/courses/1620772/files/135680461?wrap=1)[Download DrPepper.java](https://mtu.instructure.com/courses/1620772/files/135680461/download?download_frd=1)  
* [Dollar.java](https://mtu.instructure.com/courses/1620772/files/135680460?wrap=1)[Download Dollar.java](https://mtu.instructure.com/courses/1620772/files/135680460/download?download_frd=1)  
* [VendingMachine.java](https://mtu.instructure.com/courses/1620772/files/135680462?wrap=1)[Download VendingMachine.java](https://mtu.instructure.com/courses/1620772/files/135680462/download?download_frd=1)  
* [VendingMachineRunner.java](https://mtu.instructure.com/courses/1620772/files/135680463?wrap=1)[Download VendingMachineRunner.java](https://mtu.instructure.com/courses/1620772/files/135680463/download?download_frd=1)

## **Objectives**

1. Declare objects with properties and methods.  
2. Represent real world interactions as interactions between objects.  
3. Use public and private scopes for encapsulation.

## **Before the Lab**

Download all java files for the lab, but don't read through them beforehand. It will be easier to treat some methods as a black box until you're directed to look at them.

Download the Week7Lab.docx or create your own document to record the answers to your lab questions on.

## **Lab Problem 1**

### **Predict**

The `CashRegister` class file contains no errors. Separately from your partner, read the class and predict the output of the program. Then compare your predictions and resolve the differences.

### **Run**

Run the main method in the `CashRegister` class using your prefered IDE or the command line.

* What was the difference, if any, between your prediction and the execution?

### **Investigate**

In class, we used a main method in a different class from the objects we were creating. We used a main method in a class called Main to test the TallyCounter, and a main method in a class called BankAccountRunner to test the BankAccount class.

* Why might we want to use a separate class file to run our program?

   **HINT**: Copy the main method into another file named Main.java with a class named Main

### **Modify**

The owner of the store this cash register is in feels terrible every time they issue a refund, so they add 10% to the amount they take out of the register whenever they need to. Update the `CashRegister` class to support this novel business strategy.

## **Check-in 1**

Complete the check-in. Be prepared to answer the following questions:

1. What was the difference, if any, between your prediction and the execution?  
2. Why might we use a separate class file to run our program?  
3. Show your change to the `CashRegister` class.

[https\://docs.google.com/forms/d/e/1FAIpQLSecsgapZB-xfW1X9Ft-\_9thY5zI\_7B1aSMZG2wAm8M2Ke2zHw/viewform?usp=publish-editor](https://docs.google.com/forms/d/e/1FAIpQLSecsgapZB-xfW1X9Ft-_9thY5zI_7B1aSMZG2wAm8M2Ke2zHw/viewform?usp=publish-editor)

## **Lab Problem 2**

### **Predict**

Problem two deals with the interactions between many objects. `VendingMachine`, `Dollar`, `DrPepper`, and `Coke` are all classes that are used together in the `VendingMachineRunner` class.

For now, only look at the `VendingMachine` class and the `VendingMachineRunner` class.

* Based on the `VendingMachine` class, what do you think the output of `VendingMachineRunner` will be? Work together with your partner(s) to decide what will be printed. Exact output isn't required \- spend no more than 5-10 minutes on this.

### **Run**

Run the `VendingMachineRunner` class.

* Did anything unexpected happend? Did your prediction differ from the output?

### **Investigate**

The `DrPepper` class has a demonstration of a reasonable use for static variables in Object Oriented Programming design. We discussed static variables in class several weeks ago.

* What makes the type of information in the static variable different from the information in the instance (non-static) variable?  
* Can you think of a way to produce the same results without using a static variable?

### **Modify**

Create a new type of Soda/Pop/Coke of your own preferred flavor based on the classes provided. Modify the `VendingMachine` class to sell the new drink.

## **Check-in 2**

Complete the check-in. Be prepared to answer the following questions:

1. What was the difference, if any, between your prediction and the execution?  
2. What makes the type of information in the static variable different from the information in the instance (non-static) variable?  
3. Did you think of a way to produce the same results without using a static variable?  
4. Show your change to the `VendingMachine` class and the new class you made.  
5. Run the program

[https\://docs.google.com/forms/d/e/1FAIpQLScrA8JUr4RcPG45g\_HXG-IUd5V5bf10mqLgaG5XHLYti2Wx\_w/viewform?usp=publish-editor](https://docs.google.com/forms/d/e/1FAIpQLScrA8JUr4RcPG45g_HXG-IUd5V5bf10mqLgaG5XHLYti2Wx_w/viewform?usp=publish-editor)

## **Submitting your Work**

The following files should be submitted in the zip file:

1. CashRegister.java  
2. VendingMachine.java  
3. Dollar.java  
4. Coke.java  
5. DrPepper.java  
6. VendingMachineRunner.java  
7. Your new class for the VendingMachine  
8. A `.pdf` or `.txt` file with your answers to the lab questions.

## **Flash Cards**

Focus on questions and answers about objects, classes, and visibility modifiers this week. Follow the same process as in the past to make your flash cards: make 3 questions each separately, then choose the best three and make one submission for the group.

[https\://docs.google.com/forms/d/e/1FAIpQLScH1WPkq8r64h8\_0i3bouKFznjq4R7orX\_hoLRhOG\_ZBjl5jw/viewform?usp=publish-editor](https://docs.google.com/forms/d/e/1FAIpQLScH1WPkq8r64h8_0i3bouKFznjq4R7orX_hoLRhOG_ZBjl5jw/viewform?usp=publish-editor)

## **Additional Practice**

The majority of the practice problems for this week were published on canvas before the lab. You can also try the following.

### **Drink Up**

Add a drink method to each type of can. You should only be able to drink the can once. Alternatively, you could be allowed to only take a certain number of sips.

### **Saving Money**

The vending machine currently shreds your dollar and makes it unusable. Try to create a method for storing the dollar instead. Then you can check if the dollar provided is already stored.

For now, this is only easily done with a few dollars. If you'd like, you can look ahead to arrays and loops to try and use one of those to store the dollars.

