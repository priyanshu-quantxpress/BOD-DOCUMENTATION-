 Script: download_nse_most_active_scripts.py

`copy_files_src_dst.py` is a **foundational pre-processing script** in the BOD workflow.
Its sole responsibility is to **guarantee the availability of input files and directories**
at the correct locations **before any downstream processing begins**.

In a production BOD system, the most frequent causes of failure are not code issues,
but operational issues such as:
- input files arriving late or in unexpected locations
- files being required by multiple downstream processes
- partial or inconsistent file availability

This script is designed to **isolate and eliminate these risks** by acting as a
**gatekeeper for file availability**.