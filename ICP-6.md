## Objective 
Make changes to the template to display1.Login Page with [ username, password] fields, buttons [login]and [new user], which takes to the register page.Register Page with [Username, first name, Last name, Password, Confirm password] fields
 and [Register] button

***

## Code Explanation : 

In this we have added the buttons username and password buttons 
````
<ion-header>
  <ion-navbar>
  </ion-navbar>
</ion-header>

<ion-content padding style="background-color: yellowgreen">

  <form align="center">

    <p style="font-weight: bold;  color: black;">

      <ion-title><span style="color: #f4f4f4; font-size: 25px"> <b>LOGIN PAGE</b></span></ion-title><br>


    <br>
    USERNAME: <input type="text" placeholder="enter user name"><br><br>
    PASSWORD:<input type="text"   placeholder="enter password"><br><br>
    <button style="height:25px;width:100px"><b>Login</b></button><br><br>
    New User? <a (click)="goToOtherPage()">Signup</a>
    </p>
  </form>



</ion-content>
````
Adding the Registration the page and creating the buttons .
````
<ion-header>
  <ion-navbar>
  </ion-navbar>
</ion-header>

<ion-content padding style="background-color: yellowgreen">

  <form align="center">
    <p style="font-weight: bold;  color: black;">
  <ion-title><span style="color:black; font-size: 25px"><b>REGISTER PAGE</b></span></ion-title><br>


    <br>
    USERNAME: <input type="text" placeholder="enter user name"><br><br>
    FIRST NAME:<input type="text"   placeholder="enter your first name"><br><br>
    LAST NAME:<input type="text"   placeholder="enter your last name"><br><br>
    PASSWORD:<input type="text"   placeholder="enter Password"><br><br>
    CONFIRM PASSWORD:<input type="text"   placeholder="Re-enter Password"><br><br>


    <button style="height:50px;width:100px">REGISTER</button><br>
    </p>

  </form>


</ion-content>


````


## Output Screens

![Registration page](https://github.com/PrakashRavella/CS5551_Team_06_ICP/blob/master/ICP%206/Documents/Login%20Page.PNG)

![Registration Page](https://github.com/PrakashRavella/CS5551_Team_06_ICP/blob/master/ICP%206/Documents/Register%20Page.PNG)

Youtube Link :https://youtu.be/C_0037fvkX8

## Conclusion : 
We have created the first ionic application with login and registration pages 