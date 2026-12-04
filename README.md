```c
struct Me {
  const char *role;
  const char *location;
  const char *graduation;
  const char *languages[6];
  const char *experience[3];
  const char *interests[4];
};

const struct Me me = {
  .role = "Computer Engineering Student @ UBC",
  .location = "Vancouver, BC",
  .graduation = "May 2028",
  .languages = {
    "C",
    "C++",
    "Python",
    "SystemVerilog",
    "Bash",
    "Assembly (RISC-V, x86, ARM)"
  },
  .experience = {
    "Incoming Embedded Software Engineer Intern @ Fingerprint",
    "Embedded/Software Lead @ UBC Supermileage",
    "Software Engineer Intern @ OBD Experts"
  },
  .interests = {
    "Embedded Firmware",
    "Operating Systems",
    "CPU Architecture & Emulation",
    "Digital Design & Verification"
  }
};
```
