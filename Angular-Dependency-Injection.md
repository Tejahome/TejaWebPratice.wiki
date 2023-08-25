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