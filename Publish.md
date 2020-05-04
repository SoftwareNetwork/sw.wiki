# Publish Instructions

1. Prepare your project.
1. Prepare build script.
1. Set up source code repository.
1. Upload project on some hosting.
1. [Create an account](https://software-network.org/) and your [user token](https://software-network.org/u/tokens) on Software Network.
1. [Create your first publisher](https://software-network.org/u/publishers).
1. Add user token to SW settings. Run:
`
sw remote alter origin add token PUBLISHERNAME SECRETTOKEN
`
1. Run locally near build script to upload the project:
`
sw upload PREFIX
`

SW will download your sources from the public hosting using Source provided in build script.

---

PREFIX is your namespace (com/org/pub/pvt) + your publisher name + custom subdirectory inside it.
```
namespace.publisher[.subdirectory]
```

Examples:
1. org.sw.demo
1. org.boost
1. com.someorgname
1. pub.egorpugin.my.fancy.subdir
1. pvt.egorpugin.my.secret.project

