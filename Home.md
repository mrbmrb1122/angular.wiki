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


# Routing
```javascript

-- app.module.ts
import { Routes, RouterModule} from '@angular/router';

const appRoutes: Routes=[
  {path: '', component: HomeComponent},
  {path: 'users', component:UsersComponent, children:[
    {path: ':id/:name', component:UserComponent}
  ]},

  {path:'servers', component: ServersComponent , children:[
    {path:':id', component: ServerComponent },
    {path:':id/edit', component: EditServerComponent }
  ]},
  {path:'not-found', component:PageNotFoundComponent},
  {path:'**', redirectTo:'/not-found'}
]; 

@NgModule({
  declarations: [
    AppComponent, .....
    PageNotFoundComponent
  ],
  imports: [
    BrowserModule, .....
    RouterModule.forRoot(appRoutes)
  ],
  providers: [ServersService],
  bootstrap: [AppComponent]
})
export class AppModule { }

```

### Router
It is used to navigate from one component to another component. Its kind of dynamic navigate. To use Router in any component, follow the steps.
```javascript
import { Router } from '@angular/router'; 

constructor(private router: Router) { 
}

this.router.navigate(['/update-book', id]); 
```
### ActivatedRoute and Params
ActivatedRoute is an angular service that contains route specific information such as route parameters, global query params etc. Params is an angular router API that contains the parameter value. To get the parameter value from Params we need to pass key. To use ActivatedRoute and Params in our component, find the steps. 

```javascript
import { ActivatedRoute, Params } from '@angular/router';
import {Subscription} from "rxjs/index"; 

export class UserComponent implements OnInit , OnDestroy{
  user: {id: number, name: string};

  constructor(private route:ActivatedRoute, private paramsSubscription:Subscription) { }

//Fetching from URL
  ngOnInit() {
      this.user= {
        id: this.route.snapshot.params['id'],
        name: this.route.snapshot.params['name']
      };

//updating with new values.
    this.paramsSubscription=this.route.params.subscribe(
      (params:Params)=>{
        this.user.id=params['id'];
        this.user.name=params['name'];
      }
    );
  }
  ngOnDestroy(){
    this.paramsSubscription.unsubscribe();
  }
} 
```

### RouterLink and RouterLinkActive
RouterLink is a directive that is used to bind a route with clickable HTML element. RouterLinkActive is a directive that is used to add or remove CSS classes. When the HTML element with RouterLink binding is clicked then the CSS classes bound with RouterLinkActive will be active. These directives are used are follows.
```javascript
<a routerLink="/manage-book" routerLinkActive="active-link">Manage Book</a>
<a [routerLink]="['/view-detail', book.id]">View Detail</a> 
<a [routerLink]="['/users', 10, 'Madhu']">Load Anna (10)</a>   Like this: url/10/Madhu

<a [routerLink]="['/servers', server.id]" [queryParams]="{allowEdit:'1'}" [fragment]="loading"
   href="#" class="list-group-item"  *ngFor="let server of servers"> {{ server.name }}</a>   
Ex: url/servers/12?allowEdit=1#loading
```

### RouterOutlet
RouterOutlet is a directive that is used as <router-outlet>. The role of <router-outlet> is to mark where the router displays a view. Find the code snippet.

```javascript
<nav [ngClass] = "'menu'">
   <a routerLink="/home" routerLinkActive="active-link">Home</a> | 
   <a routerLink="/add-book" routerLinkActive="active-link">Add Book</a> | 
   <a routerLink="/manage-book" routerLinkActive="active-link">Manage Book</a>
</nav>   
<router-outlet></router-outlet>	
```

### Location
Location is a service that is used to interact with browser URL for example navigating back and forward. Location has methods such as go(), forward() and back() etc. To use Location service, find the following points. 
```javascript
import { Location } from '@angular/common'; 

constructor(private location: Location) { 
}

this.location.back(); 

```