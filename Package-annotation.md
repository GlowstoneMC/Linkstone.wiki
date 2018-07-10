The `@LPackage` annotation differs slightly from the `@LClassfile`, `@LField` and `@LMethod` annotation.
While the latter must be attached to any value that exists in CraftBukkit, the `@LPackage` annotation is only necessary if you want to rename a package.

Let's say we've got the package `foo.bar`.
It should be named `foo.fizz` in CraftBukkit 1.11 and `foo.buzz` in 1.12.

This can be achieve by annotating the `package-info.java` of the package `foo.bar`:

``` Java
@LPackage(version = V1_11_R1, name = "fizz")
@LPackage(version = V1_12_R1, name = "buzz")
package foo.bar;

import static net.glowstone.linkstone.annotations.Version.*;
import net.glowstone.linkstone.annotations.*;
```

One additional advice: You can use dots in the name.

The example package could be renamed to `foo.fizz.buzz` as follows:
``` Java
@LPackage(version = V1_12_R1, name = "fizz.buzz")
package foo.bar;
```