
# UT Generation Workspace Setup

## Prerequisites

Prepare workspace for UT generation with the following structure:
Rootfolder/
├── ComponentFolder
│   ├── src Folder
│   │   ├── c_file_1.c
│   │   └── c_file_2.c ....
│   ├── api Folder (Contains all header files for C Files in src Folder)
│   ├── UT_xxx folder (will be created by the prompt)

## Workflow Steps

### Step 0: Create Project Structure and Batch Files

Run `/0_create_bat.prompt` with the attachment to Copilot is the C file you want to test.

**Example:**
/0_create_bat.prompt #RBAPLCUST_Module.c

**Important**: The hash will mark that C_file as an attachment to Copilot

**This will:**

- Create `UT_<filename>` folder in the parent directory
- Generate 4 batch files: `compile_project.bat`, `generate_test.bat`, `build_test.bat`, `generate_test_summary.bat`
- Create `ipg.cop` configuration file
- Copy the source file to `UT_<filename>\src\`

---

### Step 1: Compile Project

Run `/1_compile.prompt` to compile the source file using Cantata.

**Required Inputs:**

- `[ProjectName]` - Name of the test project (e.g., "RBAPLCUST_Module")
- `[ProjectPath]` - Full path to the project folder containing UT_xxx
- `[CFileName]` - Name of the C file (e.g., "RBAPLCUST_Module.c")

**This will:**

- Execute `compile_project.bat`
- Verify compilation succeeds (warnings OK, no errors)
- Prepare for test generation phase

---

### Step 2: Generate Test Scripts

Run `/2_generate_test.prompt` to generate test cases using Cantata AutoTest Generator.

**This will:**

- Execute `generate_test.bat`
- Generate test scripts in `Cantata/tests/` directory
- Create comprehensive test cases for the source code

---

### Step 3: Build and Execute Tests

Run `/3_build_test.prompt` to compile, link, and execute the test harness.

**This will:**

- Execute `build_test.bat`
- Compile test source code and link with dependencies
- Execute test harness to collect coverage data
- Generate coverage data files (.cov, .ctr)

---

### Step 4: Generate Reports

Run `/4_report_generation.prompt` to create coverage reports and TPA documentation.

**This will:**

- Execute `generate_test_summary.bat` to create HTML/XML coverage reports
- Generate TPA (Test Progress Analysis) documentation
- Extract and report coverage metrics
- Provide final deliverable documentation

---

## Important Notes

- **Do not modify batch files** - Use them as generated
- **Only use allowed commands** - `cd` and the provided batch files
- Each phase must complete successfully before proceeding to the next
- Compilation warnings are acceptable, but errors must be resolved
- Coverage data files must be generated before reports can be created

## Deliverables

After completing all steps, you will have:

- Compiled source code with Cantata instrumentation
- Generated test scripts with comprehensive test cases
- Executed test harness with coverage data
- HTML/XML coverage reports
- TPA documentation with coverage metrics