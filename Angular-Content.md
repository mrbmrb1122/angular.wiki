### 1. Binding: 
  - **a)	Interpolation** : {{}} to get the value from TS class to HTML
  - **b)	Event binding:** (click)= Login() to send the Data to TS class
  - **c)	2 way/ngModel:**  [(ngModel)]=”LoginID” 

### 2.	Router
- **a)	Route :** To Navigate to some other pages
- **b)	ActivatedRoute :** To get params from URL
- **c)	< router-outlet> :** Needs to keep in html, so that Router TS class will call and look for routers
- **d)	**routerLink** (is a directive) :**  See more details in directive section.

### 3.	Route Guards : to Guard the pages. Like Login and all.
- a)	**CanActivate**: (ActivatedRouteSnapshot, RouterStateSnapshot):	

### 4.	Decorators/ annotations in Java:
- a)	**@Component**
- b)	**@NgModule**
- c)	**@Injectable**: Whenever we create service, we will use Injectable. So that it will be available for dependency -Injection. Ng g service AuthService.

### 5.	Directives: 
Directives have some extra special meaning in Angular. Like in Html we have name, value. In angular we have few kinds of Directives. 
- a)	**ngModel**: 2-way binding 
- b)	***ngIf**: conditions
- c)	***ngFor**: Loop
- d)	**routerLink **(is a directive) :  <a routerLink=”/todos”> Click Here</a> It is kind of Link/navigate to another page. 
- e) **ngSubmit**: to submit the form

### 6.	Pipes:
- a)	**Date**: to convert into date
- b)	**Uppercase**

### 7.	Life cycle methods
- a)	**ngInit:** will call only once whenever entire page is refreshed. 

### 8.	Dependency Injection
In java we have dependency injection to create objects automatically. In Angular if we write in Constructor it will automatically inject the object whenever its required. 

### 9. Forms:
- **ngSubmit**: to submit the form
- **ngForm**: to reference (template reference) the total form. <br/>
      ``` <form (ngsubmit)="saveForm()" #todoForm="ngForm"> ```
- **ngModel**: to reference the Form elements like text boxes, combo, dates and all elements. <br/>
``` <input type="text" #description=ngModel requuired="required"> ``` so , if we want to show errors of this in UI. We need a reference of the element which is description.<br/>
```Html <div class="error" *ngIf=todoForm.isDerty && description.isInvalid>``` Description is required filed.</div>

### 10.	Asynchronous Communication  
- a)	**Observable:**
Whenever we call Http calls/services, it may take some time (3/5 secs) to execute/get back with the result so if we do it synchronously we would wait for few seconds... Meanwhile entire browser will hang. So that’s the reason why we should call all http call asynchronously. Observable is one of the best approach to call asynchronously. Browser it won’t wait till the response got. It will execute other statements. 
- b) **Promise** :



### Questions: 
**1)	ActivatedRoute: <br/>**
this.name= this.route.snapshot.params[name];

**2)	NgModule:**

**3)	@NgModule (Angular Module) and JavaScript Module:<br/>**
Angular module is the Module where we can define @NgModule, its group of declarations, imports and etc. 
JavaScript module: Is a module/component. Each component itself we can called it as JavaScript module.
 
**4)	What is the best place/component to keep Header and footer? <br/>**
App component. If we keep it in App component, it will display in all the pages. Even though some content may change in body part.

**5)	Use of router link and disadvantage of h-ref. <br/>**
If we user a- href, entire page will be refreshed. So we have to use router link. Especially for internal page navigations we will use router link, for external page navigations (out of the project) we will user href. 

**6)	What's the use of @CrossOrigin annotation in springboot at the RestController<br/>**
It allows/serving requests which are coming from the other domains. Lets say If angular application is running on localhost:4200 and Springboot runs on localhost:8080, if we made a call from angular to Springboot, springboot it doesn't allow/serve the request. So we have to use @CrossOrigin 



