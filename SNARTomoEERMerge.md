SNARTomoEERMerge is a script to compress EER files into TIFF files.

# EERMerge: Introduction

During motion correction, a pre-determined number of EER frames will be merged without alignment, and those merged frames will be aligned to obtain a motion-corrected micrograph. Typically, the only time the user will need to access the data prior to the motion-corrected micrograph is during polishing, where particles in each merged frame are aligned semi-independently. Polishing is typically performed for near-atomic maps (better than around 4 Angstroms resolution). 

EER files are huge, on the order of hundreds of megabytes, and the EER files for one typical data set will total on the order of 1 TB. A lot of disk space can be spared by merging some EER frames (on the order of hundreds) to a smaller number of TIFF frames (on the orders of tens). 

The general form of the command is:

`snartomo-eermerge --eers "<files*.eer>" --grouping=<number_of_eer_frames_to_merge> <options>`

This script uses RELION's `relion_convert_to_tiff` program, and thus assumes that [RELION](https://github.com/3dem/relion) is in your $PATH.

# EERMerge: Examples

### Simple

`snartomo-eermerge --eers "frames/*.eer" --grouping=16 `

If not than one EER file is provided, then they must be enclosed in quotes (single or double).

Currently, the `--grouping` parameter, which represents the number of EER frames to merge, is required. A sanity check is performed to see if your settings for reasonable. For example, if you grouped more EER frames than during MotionCor2 (as evidenced by the required MotionCor2 frames file), the script will not proceed. (Otherwise, the resulting TIFF file will be sample worse than internally to during motion-correction, thus equivalent results could no longer be guaranteed.)

A MotionCor2 frame file is required. If the default filename "motioncor-frame.txt" is not used, then it must be provided, that is:

`snartomo-eermerge --eers "frames/*.eer" --grouping=16 --frame_file motioncor-frame.txt `

### Progress bar

The flag `--progress` will show a progress bar instead of information about each micrograph. For example:

`snartomo-eermerge --eers "frames/*.eer" --grouping=16 --progress`

The `--progress` flag is equivalent to `--verbosity=2`, but the former will be easier to remember.

### Falcon 4i EERs

Reading Falcon 4i EER files from a network-mounted disk can be slow (seconds to tens of seconds), so EERMerge employs a trick used by other SNARTomo commands: to temporarily copy the EER file locally.  

# EERMerge: Settings

EERMerge requires one or more EER files as input (except for the help command, triggered by `--help` or `-h`).

**Required parameters**
| Flag             | Type  | Default                | Description |
| :--------------- | :---- | :--------------------- | :---------- |
| `--eers`         | ANY   | None                   | EER files (more than one -> must be enclosed in quotes) |
| `--grouping`     | INT   | None                   | Number of EER frames to merge |
| `--frame_file`   | ANY   | motioncor-frame.txt    | Input MotionCor2 frame file |

**Optional parameters**
| Flag             | Type  | Default                | Description |
| :--------------- | :---- | :--------------------- | :---------- |
| `--tifdir`       | ANY   | EERMerge               | Output directory |
| `--verbosity`    | INT   | 4                      | Verbosity level (0..6) |
| `--progress`     | BOOL  | false                  | Flag show progress bar (equivalent to `--verbosity=2`) |
| `--log`          | ANY   | log-eermerge.txt       | Output log file (not used in testing mode) |
| `--max_mic_dose` | INT   | 50                     | Maximum electron dose (e/A2) above which a warning will be printed |
| `--min_frames`   | INT   | set in snartomo.bashrc | Minimum number of frames before printing warning |
| `--max_frames`   | INT   | set in snartomo.bashrc | Maximum number of frames before printing warning |
| `--eer_local`    | BOOL  | set in snartomo.bashrc | Flag to copy EER files locally temporarily |
| `--eer_latency`  | FLOAT | set in snartomo.bashrc | Maximum header read time (seconds) before micrograph is copied locally |
| `--eer_latency`  | FLOAT | set in snartomo.bashrc | Maximum header read time (seconds) before micrograph is copied locally |
| `--temp_local`   | ANY   | set in snartomo.bashrc | Directory to copy EER files locally |
| `--imod_dir`     | ANY   | set in snartomo.bashrc | IMOD executable directory |
| `--testing`      | BOOL  | false                  | Testing flag |
| `--delay`        | FLOAT | 0.0                    | Delay between files during testing (seconds) |
| `--debug`        | BOOL  | false                  | Debugging flag |
