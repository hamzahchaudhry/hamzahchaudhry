```c
struct Me {
  const char *role;
  const char *location;
  const char *graduation;
  const char *languages[6];
  const char *experience[2];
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
    "Software Engineer @ OBD Experts",
    "Embedded/Software Lead @ UBC Supermileage"
  },
  .interests = {
    "Embedded Firmware",
    "Operating Systems",
    "CPU Architecture & Emulation",
    "FPGA Design & Verification"
  }
};
```
