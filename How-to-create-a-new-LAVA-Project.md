To convert an open-source project to LAVA, these are the current steps. We do want to [enable support for CMake](https://github.com/panda-re/lava/issues/95), but this will be done at a later date. Please feel free to submit a Pull Request. I provided a high-level tip for approaching this.

For now, this guide uses folder names in this repository, but LAVA is built to work with any [folder](https://github.com/panda-re/lava/blob/master/python/src/pyroclastic/utils/init_host.py). This will be most visible on the [Chaff Bug](https://github.com/messlabnyu/chaffctf_chal) repository.

## Tarball Creation
1. You need to have your source code turned into a tarball. Ensure it compiles into a binary.

- Make sure that your output `Makefile` allows for passing in `CC`, `CXX`, and `CFLAGS` environment variables. LAVA uses Clang and certain environment flags needed to compile, modify source code, and inject bugs!

2. **Common Issue**: LAVA does source code pre-processing between the configure step and the `make` step. However, if the configure step fails to generate some headers needed during the `make` step, LAVA will fail. Personally, I have compiled some larger projects and manually added the necessary pre-generated headers so that the [lava pre-process](https://github.com/panda-re/lava/blob/master/python/src/pyroclastic/data/makefile.fixup) step works.

<img alt="image" src="https://github.com/user-attachments/assets/100b6ab7-80aa-450d-8880-bb416ecf1aef" />

**Also, another thing to be careful about: if you have to install other dependency packages. Right now, LAVA has no way to factor this in as well.**

You would see this error if you get messages like this,

## Setting up LAVA configurations
3. You will need to create a JSON file of configurations for your project. Create a folder, and create a sub-folder called inputs. This contains all the inputs you intend to run with your modified program, which will be injected with bugs. **The security bugs can only be injected based on the lines of code executed. The higher the code coverage of your inputs, the more places security bugs can be planted.

To create your JSON, it will look like something below

```json
{
    "name": "toy",
    "db": "toy",
    
    "tarfile": "toy.tar.gz",

    "make": "make CFLAGS+=-gdwarf-2",
    "clean": "make clean",
    "install": "make install",
    "command": "{install_dir}/bin/toy {input_file}",

    "main_file": [ "toy.c" ],

    "dataflow": true
}
```
