**USAGE OF LLMs is FORBIDDEN to generate patches, the reply to emails or to generate the application - DO NOT SEND PATCHES GENERATED WITH LLM to Linux kernel maintainers.**


---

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
- Write an email to all the project mentors announcing your intention to work on the proposal with the subject prefix [GSOC DT Bindings].
- Create a github issue under github.com/LinuxFoundationGSoC/ProjectIdeas similar to https://github.com/LinuxFoundationGSoC/ProjectIdeas/issues/1 to track all your ideas for patches/ submission details and tag mentors for their attention. 
- Join #linux-imx IRC channel on libera.chat server and introduce yourself. You can use [irccloud](https://www.irccloud.com/irc/libera.chat/channel/linux-imx) or any other IRC client.
- Before sending any contribution to the community please *do review* it with mentors first! (**VERY IMPORTANT**)
- Create a small patch that fixes a trivial issue in `drivers/staging`. See points 1) and 2) below to learn the process. Only after this patch is accepted by the community you can go and work on the next step.
- Create a small patch that converts a device tree binding `.txt` file to `yaml` (see point 3 below)
- When sending the patch to the community please add under the scissor line (`---`) a comment like this:

```
Note:
* This patch is part of the GSoC2026 application process for device tree bindings conversions
* https://github.com/LinuxFoundationGSoC/ProjectIdeas/wiki/GSoC-2026-Device-Tree-Bindings
```

## How to create a small patch?

**!!PLEASE FIRST REVIEW THE PATCHES WITH MENTORS BEFORE SENDING THEM TO THE LINUX KERNEL COMMUNITY!!**

- clone the Linux kernel tree: `git clone git://git.kernel.org/pub/scm/linux/kernel/git/next/linux-next.git`
- watch Greg-KH [presentation](https://www.youtube.com/watch?v=LLBrBBImJt4) on how to submit a patch to the linux kernel

### 1.Use `./scripts/checkpatch.pl` to fix coding style errors in linux/drivers/staging directory

- Read about how to create your first [patch](http://nickdesaulniers.github.io/blog/2017/05/16/submitting-your-first-patch-to-the-linux-kernel-and-responding-to-feedback/).
- Use ```./scripts/checkpatch.pl``` to identify issues and fix them. Not all reports are valid please discuss with mentors.
- Use: ```find ./drivers/staging/ -name '*.c' | xargs ./scripts/checkpatch.pl -f``` 
- This will help you understand how to send patches to the Linux kernel and interact with the community

### 2. Use sparse to fix static checker errors/warnings
- Use make C=2 to identify issues and fix them. Not all reports are valid please discuss with the mentors
- One simple warning to fix is ```warning: symbol XYZ was not declared. Should it be static?```. Fix this by making the function or variable static.

*** In order to get to work for conversion patches you need to have at least one patch from above merged ***

### 3. Convert .txt file to yaml 

- Watch this [presentation](https://www.youtube.com/watch?v=JrwZ4xLBU38) from Krzysztof and get a feel of the work should be done in the project.
- Look inside `Documentation/devicetree/bindings`
  - start with small and simple `.txt` file and convert it to yaml
  - discuss with your mentor about your chosen file and after that start working on the patch
- Review patch your mentors by email first and only after mentors agree with the patch send it to community.

### How to pick a good `txt` file to convert

* Look for low hanging fruits, small files, with few properties to document
* As suggested by Krzysztof Kozlowski on this [post](https://social.kernel.org/notice/Ai9hYRUKo8suzX3zNY) we should only look on converting bindings which have active DTS users. First choose bindings with DTS built by arm64 defconfig, then next choice by arm multi_v7 defconfig. Then any other ARM or different architecture DTS.
* e.g Let's say you want to convert `Documentation/devicetree/bindings/mailbox/hisilicon,hi6220-mailbox.txt`. This file documents the compatbile string `hisilicon,hi6220-mbox`. We need to check if this compatible has any active users build by arm64 defconfig.

```
$ cd linux/

# search for dts files in `arch/arm64` which are using `hisilicon,hi6220-mbox` compatbile
$ git grep hisilicon,hi6220-mbox -- arch/arm64
arch/arm64/boot/dts/hisilicon/hi6220.dtsi:                      compatible = "hisilicon,hi6220-mbox";
$ git grep hi6220.dtsi -- arch/arm64
arch/arm64/boot/dts/hisilicon/hi6220-hikey.dts:#include "hi6220.dtsi"

# We found arch/arm64/boot/dts/hisilicon/hi6220-hikey.dts to be using the `hisilicon,hi6220-mbox`
$ cat arch/arm64/boot/dts/hisilicon/Makefile 
dtb-$(CONFIG_ARCH_HISI) += hi6220-hikey.dtb

# Symbol CONFIG_ARCH_HISI builds `arch/arm64/boot/dts/hisilicon/hi6220-hikey.dts` which uses `hisilicon,hi6220-mbox` compatible string
# Check to see if this symbol is enabled by arm64 defconfig
$ cat arch/arm64/configs/defconfig | grep CONFIG_ARCH_HISI
CONFIG_ARCH_HISI=y
```

### Verify your device tree binding file - MANDATORY

Continue with file to be converted as above `Documentation/devicetree/bindings/mailbox/hisilicon,hi6220-mailbox.txt` the new yaml file will be named `Documentation/devicetree/bindings/mailbox/hisilicon,hi6220-mailbox.yaml`

The following commands will help verify that newly introduced binding is correct. Look at this [post](https://www.linaro.org/blog/tips-and-tricks-for-validating-devicetree-sources-with-the-devicetree-schema/) for more tips and tricks:

```
# validates that yaml binding itself is correct 
$ make dt_binding_check DT_SCHEMA_FILES=Documentation/devicetree/bindings/mailbox/hisilicon,hi6220-mailbox.yaml 

# validates DTB against specified schema
$ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- make CHECK_DTBS=y DT_SCHEMA_FILES=hisilicon,hi6220-mailbox.yaml hisilicon/hi6220-hikey.dtb 

# validates all bindings. Might be important if your changes affect other bindings.
$ ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- make dt_binding_check

# validates DTB against all schemas
$ ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- make CHECK_DTBS=y hisilicon/hi6220-hikey.dtb
```
Create a conversion patch and send it to mentors for review, as a reply **explain how did you verify that patch is correct**. Explain what commands did you use and paste the output of the commands.

### Resources 

* [Tips and tricks for validating devicetree sources with device tree schema](https://www.linaro.org/blog/tips-and-tricks-for-validating-devicetree-sources-with-the-devicetree-schema/)
* [How to Get Your DT Schema Bindings Accepted in Less Than 10 Iterations](https://www.youtube.com/watch?v=JrwZ4xLBU38)

Desired knowledge: C, shell scripting, make, git

Code license: GPL-2.0-only OR BSD-2-Clause

The project is considered successful if the code is accepted into mainline Linux kernel tree. 

Mentors:
 * Daniel Baluta <daniel.baluta@nxp.com>
 * Simona Toaca <simona.toaca@nxp.com>
 * Dhruva Gole <d-gole@ti.com>
 * Manorit Chawdhry <m-chawdhry@ti.com>
