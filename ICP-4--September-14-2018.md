## Objective : 

The objective of the The ICP is to create the Android application where user can change the login the application and user can change the text to the given language .

## Change The username and password : 

```
  boolean validationFlag = false;
      if(!userName.isEmpty() && !password.isEmpty()) {
            if(userName.equals("give the username you required ") && password.equals("enter the password")) {
                validationFlag = true;

            }
        }
```
In this change the usename and password details in the follwing code 

> 
Approach : 

In this Application we have to do the activites 
* 
* Login Page 
* Convert the given text language to the other language 
* Logout 

We have the Login Page where we give the details for the application 
![Login Image](https://github.com/PrakashRavella/CS5551_Team_06_ICP/blob/master/ICP%204/Documents/Login.png)


## OutPut Details  : 
We have  implemented the given criteria of the project 
https://github.com/PrakashRavella/CS5551_Team_06_ICP/blob/master/ICP%204/Documents/Output%201.png

***

## Code : 

````
   Spinner firstlang;
    String[] Language={"Telugu","Hindi","English"};
    String[] outputLanguage={"Telugu","Hindi","English"};
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_translate);
        Toolbar toolbar = (Toolbar) findViewById(R.id.toolbar);
        setSupportActionBar(toolbar);
        outputTextView = (TextView) findViewById(R.id.txt_Result);
        dropdown = (Spinner) findViewById(R.id.spinner2);
        ArrayAdapter ad = new ArrayAdapter(this,android.R.layout.simple_spinner_item,Language);
        ad.setDropDownViewResource(android.R.layout.simple_spinner_dropdown_item);
        dropdown.setAdapter(ad);

        firstlang = (Spinner) findViewById(R.id.spinner1);
        ArrayAdapter ad1 = new ArrayAdapter(this,android.R.layout.simple_spinner_item,outputLanguage);
        ad.setDropDownViewResource(android.R.layout.simple_spinner_dropdown_item);
        firstlang.setAdapter(ad1);
````
In this We have Created the Two Spinners for the process and taken the strings Language and output language 
and created the Array Adaptor ad and sent the data to the drop down.

````
public void translateText(View v) {
        TextView sourceTextView = (TextView) findViewById(R.id.txt_Email);
        String LanStore = dropdown.getSelectedItem().toString();
        String Lancode="";
        if(LanStore.equalsIgnoreCase("Telugu")){
            Lancode="te";
        }
        if(LanStore.equalsIgnoreCase("Hindi")){
            Lancode="hi";
        }
        if(LanStore.equalsIgnoreCase("English")){
            Lancode="en";
        }
        String LanStore1 = firstlang.getSelectedItem().toString();
        String Lancode1="";
        if(LanStore1.equalsIgnoreCase("Telugu")){
            Lancode1="te";
        }
        if(LanStore1.equalsIgnoreCase("Hindi")){
            Lancode1="hi";
        }
        if(LanStore1.equalsIgnoreCase("English")){
            Lancode1="en";
        }
        sourceText = sourceTextView.getText().toString();
        String getURL = "https://translate.yandex.net/api/v1.5/tr.json/translate?" +
                "key=trnsl.1.1.20151023T145251Z.bf1ca7097253ff7e." +
                "c0b0a88bea31ba51f72504cc0cc42cf891ed90d2&text=" + sourceText +"&" +
                "lang="+Lancode1+"-"+Lancode+"&[format=plain]&[options=1]&[callback=set]";//The API service URL
        final String response1 = "";
````
In this we have done the translate text function and we have also created strings and used the yandex api to procees the information .in this we have created the if condition so that the value goes to the api and gives the necessary output .


## Conclusion : 

The Translate application is achieved using the Android spinner and the and the Yandex API

## References : 
* 1.https://tech.yandex.com/translate/
* 2.https://developer.android.com/guide/topics/ui/controls/spinner


Linear Layout  -  Arranges elements either vertically or horizontally. i.e. in a row or column.

Relative Layout - Arranges elements relative to parent or other elements. When you have scenarios like - place this TextView in right of ImageView and below particular EditText - Relative Layout can help in that scenarios.

ConstraintLayout - is mainly designed for the programmers so that they can easily design the layout using the Visual Editor instead of building the layout with hand via XML. 


2. 
Implicit Intent : In this Android Components should perform which is called Component


Explicit intent : specifies the component to be invoked from activity i.e , we can  call other activity with in the program .

3.No there is No need of main program in android Because we have the onCreate() function which automatically starts the process so there is no need of main function in Android















