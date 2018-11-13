Welcome to the angular wiki!

Data Bindings:
- Property Binding Examples:<br/>
     There are 3 types of Property binding examples:<br/>
       - Element<br/>
       - Component<br/>
       - Directive<br/>

Syntax :<br/>
Property binding target will use the below syntax.<br/> 
1. Bracket [] <br/>
2. bind- prefix <br/>
3. Interpolation {{expression}} <br/>
We can choose any of the above syntax for property binding that fits to our readability point of view.<br/>


```javascript

app.html:
        <h1>Element Property binding exmaple</h1>
        <div class="required">Hello Wordl!</div>
        <div [class.required]="isReq">Hello Wordl!</div>
        <div class="required" [class.optional]="isOptional('yes')">Hello Wordl!</div>
        <div class="required" [class.optional]="isOptional('no')">Hello Wordl!</div>
        <div class="required optional" [class.optional]="isOptional('no')">Hello Wordl!</div>

       <div>
         <p>Logo: <img [src]="website.logo"></p>
         <p>Website Name : <label>{{website.name}}</label></p>
         <p>WebSite <a bind-href="website.url">Concrete</a></p>
       </div>

       <h1>Component property binding example</h1>
       <app-msg prefixMsg="Website name is " [siteName]="website.name"> </app-msg>

       <h1>Directive property binding example</h1>
       <p [ngClass]="'required optional'"> Angular 2 Property Binding Example </p>

msg.html:
      <p>
        {{prefixMsg}} {{siteName}}
      </p>

msg.ts:
   @Input() prefixMsg:string;
   @Input() siteName:string;

app.ts:
    website = {
       name : 'ConcretePage',
       url : 'http://www.concretepage.com',
       logo : '../favicon.ico',
       description: 'Learn angular 2 property binding.'
    }

app.css
    .required{
        color: green;
        font-size: 30px;
    }
    .optional {
        color: red;
        background-color: cyan;
        font-family: cursive;
    }

```
- Attribute binding: 
```javascript
      - html:
      <table [border]="bdr" [attr.height]="h" [width]="w">
      - .ts class
        h = 300;
	w = 200;
	bdr = 5;
```
  - class binding:
```javascript
      <div class="required">Hello Wordl!</div>
      <div [class.required]="isReq">Hello Wordl!</div>
      <div class="required" [class.optional]="isOptional('yes')">Hello Wordl!</div>
      <div class="required" [class.optional]="isOptional('no')">Hello Wordl!</div>
      <div class="required optional" [class.optional]="isOptional('no')">Hello Wordl!</div>
```
- Event binding: <br/>
    Target event is enclosed within parenthesis ( ) or can be used with canonical form using prefix on- to perform event 
    binding. 
```javascript
   <div>
      <button (click)="isValid=true">True</button>
      <button (click)="isValid=false">False</button>
      <br/>
      Updated Value={{isValid}}
   </div>
 
   <div>
      <input on-keydown="msg2='Key down'" (keyup)="msg2='Key Up'" >
      {{msg2}}
   </div>
```

- Style binding: <br/>
Style property binding can be achieved with bracket [], bind- keyword and interpolation {{}}. Now find the code to use style binding.
```javascript
   <p [style.color] = "result > 30 ? 'blue' : 'green'"> Hello Color World! </p>
   <p bind-style.color = "result > 30 ? 'blue' : 'green'"> Hello Color World! </p>
   <p style.color = "{{result > 30 ? 'blue' : 'green'}}"> Hello Color World! </p>  
```
- Two-Way Data Binding <br/>
Two-way binding uses the syntax as [()] or bindon- keyword. Two-way binding uses the syntax of property binding and event binding together. Property binding uses the syntax as bracket [] or bind- and event binding uses the syntax as parenthesis () or on- and these bindings are considered as one-way binding.<br/>
If two-way binding is taking place at HTML element level such as in input box or select box then we will use ngModel for target name as [(ngModel)]
```javascript
   <input [value] ="myMsg" (input)="myMsg=$event.target.value"/> 
   <input [ngModel] ="myMsg" (ngModelChange) ="myMsg=$event"/> 
   <msg-app [(cdMsg)] ="msg"> </msg-app> 
```