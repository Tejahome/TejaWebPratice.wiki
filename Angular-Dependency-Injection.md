@Injectable()

### The @Injectable decorator should be added to any service that uses dependency injection (DI).
### The @Injectable decorator together with the ‘providedIn’ option means the service should not be added within the providers’ array of a module.
### It means a service having dependencies of its own
### It tells the angular something can be injected in the service class
### we use injectable on the receiving service.
### since you want to inject something into the service class, we need to decorate the service class with injectable decorator.

```
@Injectable()
export class UserService
{
constructor(private logger:LoggerService)
}


```

In order to inject a service inside another service we need to follow 3 steps.

1) Tell the angular how to inject . we use constructor . ex: constructor(private logger: LoggerServcie)
2) we need to use @Injectable()
3) we need to provide that service at root level. Providers:[LoggerService]


providers:[UserService]

when we are providing user service like this, behind the scenes what angular does this it converts this line into object.
Providers:[{provide:UserService, useClass: UserService}]

Provide: this property bascially unique identifier for registering the class. which we also call as token. this token acts like a key.
this unique identifier can be of type , string value or injection token.
useClass: which class needs to be instantiated for the token.

#### instead of using type here lets use string value.
{provide: 'User_service', useClass:UserService}

we need to tell the angular that we can use that by using @inject decorator.

constructor(@inject('user_service) private userservice:Userservice)

### instead of using the string value we can inject the token. string probe to error.

export const User_token=new InjectToken<UserService>('User_Service');

{provide: User_token, useClass: UserService}


In component:

import {user_token} '../../'

constructor(@Inject(User_token') private userService: UserService)

```
import { Injectable } from '@angular/core';

@Injectable({
  providedIn: 'root',
})
export class UserService {
}
```

You can now inject UserService anywhere in your application.

The service itself is a class that the CLI generated and that's decorated with @[Injectable](https://angular.io/api/core/Injectable)(). By default, this decorator has a providedIn property, which creates a provider for the service. In this case, providedIn: 'root' specifies that Angular should provide the service in the root injector.



Provider scope:

When you add a service provider to the root application injector, it's available throughout the application. Additionally, these providers are also available to all the classes in the application as long they have the lookup token.

You should always provide your service in the root injector unless there is a case where you want the service to be available only if the consumer imports a particular @[NgModule](https://angular.io/api/core/NgModule).


providedIn and NgModules
It's also possible to specify that a service should be provided in a particular @[NgModule]. For example, if you don't want UserService to be available to applications unless they import a UserModule you've created, you can specify that the service should be provided in the module:


```
import { NgModule } from '@angular/core';

import { UserService } from './user.service';

@NgModule({
  providers: [UserService],
})
export class UserModule {
}
```

###storage.service.ts
```
@Injectable()
export class StorageService {
  get(key: string) {
    return `${key} base`;
  }
}

```
###local-storage.service.ts
```
@Injectable()
export class LocalStorageService extends StorageService {
  get(key: string) {
    return `${key} local`;
  }
  // there is more than what we have here
}

```

```
  providers: [
    {
      provide: StorageService,
      useClass: LocalStorageService,
    }
  ],

StorageService is a token and we are telling DI to create an instance of the LocalStorageService class dependency whenever StorageService is injected.
```

useClass - Replace the current dependency with a new instance of something else
useExisting - Replace the current dependency with an existing dependency
useValue - Replace the current dependency with a new value
useFactory - Use a factory method to determine which dependency to use based on a dynamic value


```
@Component({
  providers: [{
    provide: USER_CONFIG_TOKEN,
    useValue: { language: 'jp' } 
  }]
})
export class MyUserProfileComponent {
  constructor(
    @Inject(USER_CONFIG_TOKEN) private userConfig: UserConfig
  ) { }
}


@NgModule({
  imports: // imports here
  declarations: // declarations here
  providers: [{
    provide: USER_CONFIG_TOKEN,
    useFactory: (config: UserConfig) => config.language === 'jp' ? '🇯🇵' : '🏁',
    deps: [UserConfig]
  }]
})
export class AppModule { }
```


```
const APP_CONFIG =  Object.freeze({
  serviceURL: 'www.serviceUrl.comapi',
  IsDevleomentMode: true
})

 providers: [
    { provide: 'APP_CONFIG', useValue: APP_CONFIG }
  ]

export class AppComponent {  
constructor(
    @Inject('APP_CONFIG') public appConfig: any
  ) {}
}

You can also provide a function

providers: [
    {
      provide: 'FUNC',
      useValue: () => {
        return 'hello';
      }
    }
  ]

export class AppComponent {
  constructor(
    @Inject('FUNC') public someFunc: any
  ) {
    console.log(someFunc());
  }


```

###useFactory

providers: [
    { provide: LoggerService, useClass: LoggerService },
 
    { provide: 'USE_FAKE', useValue: true },
 
    {
      provide: ProductService,
      useFactory: (USE_FAKE, LoggerService) =>
        USE_FAKE ? new FakeProductService() : new ProductService(LoggerService),
      deps: ['USE_FAKE', LoggerService]
    }
  ]

We need to pass all the dependency of the as the argument to the factory function. The injector uses the deps array (third argument) to resolve the dependencies and inject them.


useFactory: (USE_FAKE, LoggerService)

inside the factory function, we either return FakeProductService or ProductService depending on the value of USE_FAKE

=>
   USE_FAKE ? new FakeProductService() : new ProductService(LoggerService)

In the last option, we need to tell the Injector how to inject the dependencies of the Factory function itself. Note that order must be the same as that of the factory function argument.

deps: ['USE_FAKE', LoggerService]

![image](https://github.com/Tejahome/TejaWebPratice/assets/37201530/0761a3f6-57b8-4243-aa87-a9adf98f0735)

```
// logger-factory.service.ts
import { HttpClient } from '@angular/common/http';
import { HttpLoggerService } from './http-logger.service';
import { LoggerService } from './logger.service';

export function LoggerFactoryService(
  httpClient: HttpClient,
  environment: any
) {

  if(
    environment['production']
  ){
    return new HttpLoggerService(
      httpClient
    );
  } else {
    return new LoggerService();
  }

}

@NgModule({
  declarations: [
    AppComponent
  ],
  imports: [
    BrowserModule,
    AppRoutingModule,
    HttpClientModule
  ],
  providers: [
    { provide: 'ENVIRONMENT', useValue: environment },
    {
      provide:LoggerService,
      useFactory: LoggerFactoryService,
      deps: [
        HttpClient,
        'ENVIRONMENT'
      ]
    }
  ],
  bootstrap: [AppComponent]
})
export class AppModule { }
```
