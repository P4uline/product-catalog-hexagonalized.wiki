Welcome to the product-catalog-hexagonalized wiki!

# Erreur rencontrées

```
Unexpected exception
CreationException: Unable to create injector, see the following errors:

1) No implementation for com.darva.pfeagira.business.services.SecurityPort was bound.
  while locating com.darva.pfeagira.business.services.SecurityPort
    for the 1st parameter of com.darva.pfeagira.infra.web.controllers.HomeController.<init>(HomeController.java:25)
  while locating com.darva.pfeagira.infra.web.controllers.HomeController
    for the 2nd parameter of router.Routes.<init>(Routes.scala:42)
  at play.api.inject.RoutesProvider$.bindingsFromConfiguration(BuiltinModule.scala:130):
Binding(class router.Routes to self) (via modules: com.google.inject.util.Modules$OverrideModule -> play.api.inject.guice.GuiceableModuleConversions$$anon$4)

1 error
```

Solution : On rencontre cette erreur lorsque guice n'arrive pas binder un type avec une instance. En l'occurence l'erreur ci-dessus arrive car SecurityPort est une interface et guice ne sait pas l'associer à une classe concrète. Pour corriger l'erreur il faut déclarer dans la Module.java le binding entre l'interface et le type concrèt associé.

```
public class Module extends AbstractModule {
    
    @Override
    public void configure() {
        bind(EntrepriseAssuranceServicePort.class).to(EntrepriseAssuranceService.class);
        bind(UtilisateurServicePort.class).to(UtilisateurService.class);
        bind(ExploitantServicePort.class).to(ExploitantService.class);
        bind(SecurityPort.class).to(DeadboltHandler.class);
    }
}
```



