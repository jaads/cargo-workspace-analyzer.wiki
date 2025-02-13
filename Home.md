The cargo-workspace-analyzer inspects the coupling of dependancies within a Cargo workspace.
Packages should be loosly coupled and should have a high cohesion.    
This tool identifies the coupling and hence architectural depts with the package organization. 

# Metrics
Definitions (from Robert C. Martin’s Stability Metrics)
## Afferent Coupling (Ca):
* The number of other packages that depend on a given package, so the number of incoming dependencies.
* A package with high Ca is likely critical for the system, and changes to it will have a wide impact.
* Defined by Robert C. Martin in “Design Principles and Design Patterns” (2000).

## Efferent Coupling (Ce):
* The number of packages that a given package depends on, so the number of outgoing dependencies.
* A package with high Ce may be fragile because changes in its dependencies can affect it.
* Defined by Robert C. Martin in “Design Principles and Design Patterns” (2000).

## Instability Metric
* Used to measure the flexibility of a module/package.
* A ratio that helps understand how “volatile” a package is
   - I = 0 means the package is very stable (many depend on it but it doesn’t depend on others).
   - I = 1 means the package is volatile (depends on others but isn’t depended upon much).
* Defined by Robert C. Martin in “Design Principles and Design Patterns” (2000).

