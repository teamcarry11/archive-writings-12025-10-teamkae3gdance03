# grainion - the λ prompt for redox OS

**grainorder**: xzvsha  
**timestamp**: 12025-10-30--1035-pdt  
**source**: https://github.com/teamprecision06/grainion  
**org**: teamprecision06  
**team**: team 06 (virgo ♍ / VI. the lovers)  
**author**: kae3g

---

## grainmirror metadata

this is a **grainmirror** of the active readme from `teamprecision06/grainion`.

**grainmirror purpose**: create immutable temporal snapshots of active development repos in the teamkae3gtravel12 grainstore.

**relationship**:
- **active source**: `/home/xy/github/teamprecision06/grainion/readme.md`
- **grainmirror**: this file
- **temporal anchor**: grainorder `xzvsha` + timestamp `12025-10-30--1035-pdt`

---

## what is grainion?

**grainion** is grainzsh's cousin for **redox OS** - bringing the same λ prompt elegance to ion shell.

like grainzsh wraps your zsh terminal in loving precision, grainion does the same for redox's ion shell.

**the λ (lambda) prompt**: functional. pure. mathematical. beautiful.

---

## why ion? why redox?

### **redox OS philosophy**
- **microkernel architecture** (not monolithic linux)
- **written in rust** (memory-safe, fast)
- **scheme-based resources** (file:, network:, time:)
- **minimal** (runs on 1GB RAM!)

### **ion shell philosophy**
- **modern syntax** (not bash-compatible)
- **rust implementation** (no C legacy)
- **simple** (no posix complexity)
- **fast** (efficient, minimal)

### **grain network alignment**
- **sovereignty** (own your OS, not just your userspace)
- **rust ecosystem** (steel + redox + ion)
- **minimalism** (less is more)
- **educational** (learn from first principles)

---

## the λ prompt

```ion
λ
```

clean. functional. perfect.

**same as grainzsh!** the λ prompt unifies:
- **zsh** (linux/mac/ubuntu) via `grainzsh`
- **ion** (redox OS) via `grainion`

one prompt. two shells. full sovereignty. ⚒️

---

## configuration example

```ion
# ~/.config/ion/initrc
# grainion - ion shell configuration for redox OS

# THE λ PROMPT
let PROMPT = "λ "

# STEEL AUTO-INSTALL CHECK
if not command -v steel > /dev/null
    echo "⚒️ steel not found - installation needed!"
    echo "⚒️ visit: https://github.com/mattwparas/steel"
end

# GRAIN ALIASES
alias gb = 'steel ~/grain/grainbarrel/grainbarrel.scm'
alias gt = 'steel ~/grain/graintime/graintime.scm'
alias grain = 'cd ~/grain'

# GREETING
echo "λ grainion loaded (redox OS edition) ⚒️"
```

---

## sovereignty stack

```
hardware (framework 16)
    ↓
hypervisor (QEMU/KVM)
    ↓
OS (redox - rust microkernel)
    ↓
shell (ion - rust shell)
    ↓
lisp (steel - rust scheme)
    ↓
grain (sovereign computing)
```

**full rust stack. full sovereignty.** ⚒️

---

## integration with team06

### **the four choices**

```
spring/summer → grainenvvars (environment config)
fall/winter   → grainzsh (zsh on linux/mac/ubuntu)
               → grainion (ion on redox OS)         ← YOU ARE HERE
haute couture → clojure-s6 (bespoke supervision)
prêt-à-porter → clojure-sixos (ready-to-wear OS)
                → redox OS (rust microkernel OS!)
```

**grainion is the redox edition of grainzsh** ⚒️

---

## current status (12025-10-30--1035-pdt)

✅ redox 0.9.0 stable downloaded  
✅ booted in QEMU  
✅ orbital GUI working  
✅ ion shell responsive  
✅ grainion repo created  
✅ readme written  
✅ pushed to github  

### **next steps**

⚒️ test initrc config in redox VM  
⚒️ verify steel installation on redox  
⚒️ create template/personal structure  
⚒️ test grain aliases  
⚒️ integrate with grain package manager  

---

## links

- **grainSOURCE**: https://github.com/teamprecision06/grainion
- **redox OS**: https://redox-os.org
- **ion shell**: https://doc.redox-os.org/ion-manual/
- **steel lisp**: https://github.com/mattwparas/steel
- **grainzsh** (zsh edition): https://github.com/grain12pbc/grainzsh
- **team06**: https://github.com/teamprecision06

---

## the lovers' wisdom

*"your shell is your daily companion.*  
*your prompt is your constant guide.*  
*your OS is your foundation.*  
*your philosophy is your sovereignty.*

*choose λ for function.*  
*choose ion for simplicity.*  
*choose redox for sovereignty.*  
*choose grain for wisdom.*

*grainion: where ion meets grain.*  
*redox edition: rust, minimal, sovereign."* ⚒️

---

**teamprecision06 (virgo ♍ / VI. the lovers)**  
**ion shell for redox OS**

⚒️ **now == next + 1** ⚒️

---

*"fashion fades, style is eternal." - coco chanel*  
*"λx.x" - alonzo church (identity)*  
*"choose your shell with love." - the lovers*  
*"from rust, by rust, for rust." - redox OS*

---

## license

MIT OR apache-2.0

copyright (c) 12025 grain network

permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "software"), to deal in the software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the software, and to permit persons to whom the software is furnished to do so, subject to the following conditions:

the above copyright notice and this permission notice shall be included in all copies or substantial portions of the software.

the software is provided "as is", without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose and noninfringement. in no event shall the authors or copyright holders be liable for any claim, damages or other liability, whether in an action of contract, tort or otherwise, arising from, out of or in connection with the software or the use or other dealings in the software.

---

licensed under the apache license, version 2.0 (the "license"); you may not use this file except in compliance with the license. you may obtain a copy of the license at:

http://www.apache.org/licenses/LICENSE-2.0

unless required by applicable law or agreed to in writing, software distributed under the license is distributed on an "as is" basis, without warranties or conditions of any kind, either express or implied. see the license for the specific language governing permissions and limitations under the license.

