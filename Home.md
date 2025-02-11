Welcome to the cargo-workspace-analyzer wiki! 

The cargo worksapce analyzer inspect a the dependancies within a Cargo workspace.
It aims to find architectural depts with the code organization. Generally speaking, a code should be loosly coupled and should have a high cohesion.    

# Metrics
Definitions (from Robert C. Martin’s Stability Metrics)
## Afferent Coupling (Ca):
* The incomming dependencies
* The number of other packages that depend on a given package.
* A package with high Ca is likely critical for the system, and changes to it will have a wide impact.

## Efferent Coupling (Ce):
* The outgoing dependencies
* The number of packages that a given package depends on.
* A package with high Ce may be fragile because changes in its dependencies can affect it.

## Instability Metric
* A ratio that helps understand how “volatile” a package is
   - I = 0 means the package is very stable (many depend on it but it doesn’t depend on others).
   - I = 1 means the package is volatile (depends on others but isn’t depended upon much).
