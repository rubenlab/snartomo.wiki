SNARTomoAnimate makes movies from MRC files: either stacks or volumes.

The general form of the command is:

`snartomo-animate <volume_or_stack> <options>`

This script uses the image-processing package [IMOD](https://bio3d.colorado.edu/imod/) and the multimedia package [FFmpeg](https://ffmpeg.org/).

# Animate: Examples

### Simple

`snartomo-animate PN17_ctrl_grid1_lam10_ts_011_newstack_full_rec_deconv.mrc`

### Downsample

`snartomo-animate PN17_ctrl_grid1_lam10_ts_011_newstack_full_rec_deconv.mrc --bin 2`

Volumes and even more so micrograph stacks are large, and the resulting full-size movies would be correspondingly large, both in terms of disk space and in resolution compared to typical display devices. For example, for 4096x4096 micrograph stacks, binning by a factor of 4 or 8 would be reasonable. For 3D reconstructions, which are often binned already, a factor of 2 or 4 could be OK. The final dimensions of the movie will be displayed on the screen upon execution.

### Central images

`snartomo-animate PN17_ctrl_grid1_lam10_ts_011_newstack_full_rec_deconv.mrc --bin=2 --range 100`

When animating either tilt series or slices through tomograms, the first and last images are often not interesting. A single parameter "N" following the `--range` flag will select the central N images.

### Specific range of images

`snartomo-animate PN17_ctrl_grid1_lam10_ts_011_newstack_full_rec_deconv.mrc --bin=2 --range "201 334"`

Two space-delimited parameters following the `--range` flag, surround by quotes (single or double), will select only that range of images.

### Back and forth

You may wish to play the movie forwards and then backwards. To do so, add the `--zigzag` flag:

`snartomo-animate PN17_ctrl_grid1_lam10_ts_011_newstack_full_rec_deconv.mrc --bin=2 --zigzag`

_NOTE:_ Some video players such as VLC can loop videos, which may also be helpful.

### Enhance contrast

`snartomo-animate PN17_ctrl_grid1_lam10_ts_011_newstack_full_rec_deconv.mrc --bin=2 --options=brightness=-0.5:contrast=3`

The default contrast may be low, so the contrast can be modulated by FFmpeg with the `--options` flag.

In the example below, the following options have been used:
  * brightness -> -0.5, which can range from -1 to +1
  * contrast -> 3, which can range from -1000 to +1000

Trial and error may be required. If multiple parameters are set, they are delimited by colons, like in the example above.

_ADVANCED_: Rather than run `snartomo-animate` repeatedly with different filter options, you could simply run FFMPEG's `ffplay -vf eq=<options>` on the unfiltered movie with the options that you want to test.

[[https://github-production-user-asset-6210df.s3.amazonaws.com/12241752/264311971-ef22949a-bae5-481b-bc72-951e9606da01.png]]

A full description of the filter options can be found at [[https://ffmpeg.org/ffmpeg-filters.html#eq]].

# Animate: Settings

| Flag           | Type | Default                | Description |
| :------------- | :--- | :--------------------- | :---------- |
| `--bin`        | INT  | 1                      | Downsampling factor |
| `--output`     | ANY  | None                   | Output filename stem (w/ extension, default->stem of input + default_format) |
| `--axis`       | ANY  | None                   | Axis to animate (stack default -> 'z', volume default -> shortest axis) |
| `--range`      | ANY  | None                   | Range of images (single value for central N, quoted & space-delimited for first+last) |
| `--options`    | ANY  | None                   | For complete options see [FFmpeg.org](https://ffmpeg.org/ffmpeg-filters.html#eq), see example above |
| `--zigzag`     | BOOL | False                  | Flag to play video forward and backward |
| `--fps`        | INT  | 25                     | Frames per second |
| `--format`     | ANY  | avi                    | Video format |
| `--bps`        | ANY  | None                   | Bit rate, bits per second (default -> automatic) |
| `--verbosity`  | INT  | 2                      | Verbosity level (0..4) |
| `--save_imgs`  | BOOL | False                  | Flag to save intermediate images |
| `--imod_dir`   | ANY  | set in snartomo.bashrc | IMOD executable directory |
| `--temp_local` | ANY  | set in snartomo.bashrc | Directory for temporary files |

# Troubleshooting

### Video looks corrupted and pixelated in some movie players

Some videos look corrupted and pixelated using specific video players, e.g., vlc. In preliminary tests, using AVI format videos alleviated this problem, so the default format was changed to AVI.

