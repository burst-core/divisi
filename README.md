# divisi

Cloud bursting for C and C++. divisi runs a function over many items on
AWS ECS Fargate workers in your own AWS account, and returns the results in
order. It is the C/C++ member of the [burst family](https://burst-core.dev/).

> **Status: not yet usable.** The 0.1.0 work is tracked in this repo's
> [issues](https://github.com/burst-core/divisi/issues) and the
> [v0.1.0 milestone](https://github.com/burst-core/divisi/milestones). It
> depends on the shared engine and worker supervisor in burst-core
> ([burst-core#97](https://github.com/burst-core/burst-core/issues/97),
> [burst-core#98](https://github.com/burst-core/burst-core/issues/98)).

*Divisi* is the direction in an orchestral part that tells one section to
divide its line among several players, which is what a map does. Like
[tacet](https://github.com/scttfrdmn/tacet) for C#, the name comes from
music, since C is a note.

## Planned design

- One library for both languages: a C11 core with a C ABI (JSON text in and
  out, opaque handles, no struct layouts), plus a header-only C++17 wrapper
  with typed functions and the nlohmann/json codec.
- Functions are mapped by name. Your own program is the worker: in ECS it
  starts in worker mode and runs the registered function.
- AWS work is done by [burst-core](https://github.com/burst-core/burst-core):
  `burst-core job` on your machine, and `burst-core worker exec` as the worker
  image's entrypoint. divisi itself has no AWS code.
- Worker images are built from source in Docker with gcc/g++ for linux/amd64
  (the default) or linux/arm64, through a CMake helper.

```cpp
#include <divisi/divisi.hpp>

struct P { double alpha; int seed; };
NLOHMANN_DEFINE_TYPE_NON_INTRUSIVE(P, alpha, seed)

int main(int argc, char** argv) {
  static const auto sim = divisi::fn<P, double>("simulate", [](const P& p) { return simulate(p); });
  if (divisi::is_worker(argc, argv)) return divisi::run_worker();

  std::vector<double> r = divisi::map(sim, grid, divisi::options().workers(50).cpu(2));
}
```

The API above is a design sketch and will change.

## License

Apache-2.0. See [LICENSE](LICENSE).
