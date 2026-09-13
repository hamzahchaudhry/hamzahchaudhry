```cpp
#include <vector>
#include <string>

struct Me {
    std::string role = "Computer Engineering Student @ UBC";
    std::string location = "Vancouver, BC";
    std::string graduation = "May 2028";

    std::vector<std::string> languages = {
        "C++", "C", "Python", "SystemVerilog", "Bash",
        "Assembly (RISC-V, x86, ARM)"
    };

    std::vector<std::string> experience = {
        "Software Engineer @ OBD Experts",
        "Embedded/Software Lead @ UBC Supermileage"
    };

    std::vector<std::string> interests = {
        "Embedded Firmware",
        "Operating Systems",
        "CPU Architecture & Emulation",
        "FPGA Design & Verification"
    };
} me;
```
