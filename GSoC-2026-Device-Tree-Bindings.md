## Proposal 1: Convert device tree bindings to DT schema

1 contributor medium-size (175hours)

Level of difficulty: Intermediate

Historically device tree bindings were written in plain `.txt` files. These files serve only as documentation but they cannot really be used to validate the syntax used in device tree files.

In order to improve validation of dts files, Linux kernel switched to writing device tree bindings using [json-schema](https://www.kernel.org/doc/Documentation/devicetree/writing-schema.rst).

The goal of the project is to convert as much `.txt` files into `.yaml` json-schema files. 

```
$ linux/Documentation/devicetree/bindings$ find . -name '*.txt' | wc -l
825
```

You can have a look at this [example](https://lore.kernel.org/lkml/20230211134755.86061-1-krzysztof.kozlowski@linaro.org/T/) of a conversion patch looks like.

Before writing your proposal you need to:
- Write an email to project Mentor announcing your intention to work on the proposal.
- Join #linux-imx IRC channel on libera.chat server and introduce yourself. You can use [irccloud](https://www.irccloud.com/irc/libera.chat/channel/linux-imx) or any other IRC client.
- Watch this [presentation](https://www.youtube.com/watch?v=JrwZ4xLBU38) from Krzysztof and get a feel of the work should be done in the project.
- Before sending any contribution to the community please *do review* it with mentors! 
- Create a small patch that fixes a trivial issue in `drivers/staging`. See points 1) and 2) below to learn the process. Only after this patch is accepted by the community you can go and work on the next step.
- Create a small patch converts a device tree binding `.txt` file to `yaml` (see point 3 below)


How to create a small patch?

*** PLEASE FIRST REVIEW THE PATCHES WITH MENTORS BEFORE SENDING THEM TO THE LINUX KERNEL COMMUNITY***

- clone the Linux kernel tree: `git clone git://git.kernel.org/pub/scm/linux/kernel/git/next/linux-next.git`
- watch Greg-KH [presentation](https://www.youtube.com/watch?v=LLBrBBImJt4) on how to submit a patch to the linux kernel

### 1.Use ./scripts/checkpatch.pl to fix coding style errors in linux/drivers/staging directory

- Read about how to create your first [patch](http://nickdesaulniers.github.io/blog/2017/05/16/submitting-your-first-patch-to-the-linux-kernel-and-responding-to-feedback/).
- Use ```./scripts/checkpatch.pl``` to identify issues and fix them. Not all reports are valid please discuss with mentors.
- Use: ```find ./drivers/staging/ -name '*.c' | xargs ./scripts/checkpatch.pl -f``` 
- This will help you understand how to send patches to the Linux kernel and interact with the community

### 2. Use sparse to fix static checker errors/warnings
- Use make C=2 to identify issues and fix them. Not all reports are valid please discuss with the mentors
- One simple warning to fix is ```warning: symbol XYZ was not declared. Should it be static?```. Fix this by making the function or variable static.

*** In order to get to work for conversion patches you need to have at least one patch from above merged ***
### 3. Convert .txt file to yaml 

- look inside `Documentation/devicetree/bindings`
  - start with small and simple `.txt` file and convert it to yaml
  - discuss with your mentor about your chosen file and after that start working on the patch
- Watch again the [presentation](https://www.youtube.com/watch?v=JrwZ4xLBU38) and 
- Review patch your mentor by email first and after that send it to community
- Always verify your patch before submitting for review
  - `make dt_binding_check DT_SCHEMA_FILES=Documentation/devicetree/bindings/trivial-devices.yaml`
  - `make dtbs_check DT_SCHEMA_FILES=Documentation/devicetree/bindings/trivial-devices.yaml`
  - `make DT_CHECKER_FLAGS=-m dt_binding_check`

### How to pick a good `txt` file to convert

* Look for small files, with few properties to document
* The file should document a `compatible` string that has a driver associated
* e.g Let's say you want to convert Documentation/devicetree/bindings/hwmon/max6697.txt file. Pick one of the compatible strings that it documents and see if there is any driver using it.
```
$ cd linux/
$ git grep maxim,max6581
drivers/hwmon/max6697.c
```

Desired knowledge: C, shell scripting, make, git

Code license: GPL-2.0-only OR BSD-2-Clause

The project is considered successful if the code is accepted into mainline Linux kernel tree. 

Mentors:
 * Daniel Baluta <daniel.baluta@nxp.com>
 * Simona Toaca <simona.toaca@nxp.com>
 * Dhruva Gole <d-gole@ti.com>
