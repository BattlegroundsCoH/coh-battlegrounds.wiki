# Introduction
The `CoH2:BG Console Tool` is a developer tool to streamline processes of the development process. It is also used to test code that needs specific contexts. This tool is not released anywhere and will require you to download this repository and build the executable yourself. The executable is sensitive to the filesystem and works relative to the developer version of the battlegrounds launcher.

## Commands
The tool has several commands that are given to the application through command line arguments. Alternatively, the tool can be launched using REPL mode, which will allow users to run several commands in a single session. The use of the application is listed below. An updated list can be found by running the application with the `-help` flag or by typing gibberish in REPL mode.
```
Battlegrounds-Console usage:

gfxverify: Verifies the integrity of a gfx file.
        -f: Specifies the file to verify integrity of. (Default = '')

gfxdir: Compiles directory gfx content into a gfx data file.
        -d: Specifies the directory to compile. (Default = '')
        -o: Specifies the name of the file to output gfx map to. (Default = 'gfx.dat')
        -v: Specifies the gfx version to target. (Default = '200')
        -r: Specifies regex pattern to select specific files in folder to compile. (Default = '')

company-test: Compiles a German and Soviet test company using the most up-to-date version.
        -s: Specifies the Soviet company should *NOT* be generated.
        -g: Specifies the German company should *NOT* be generated.
        -raw: Specifies the output format should not be formatted.

coh2-extract-maps: Verifies the integrity of a gfx file.
        -o: Specifies output directory. (Default = 'archive_maps')
        -t: Specifies if the testmap should be read instead

campaign: Verifies the integrity of a gfx file.
        -c: Specifies the directory to compile (Default = '')
        -o: Specifies compiled campaign output file. (Default = 'campaign.camp')

replay: Runs an analysis of the most recent replay file (or otherwise specified file).
        -playback: Specifies the playback file to analyse. (Default = 'temp.rec')
        -json: Specifies the analysis should be saved to a json file.

server-check: Will send a ping request to the server and time the response time.

mini: Basic minimap position translator functionality testing
        -s: Specifies the scenario to map (Default = '2p_coh2_resistance')

mki: Makes an installer file (Zips the release build folder and attempts to compile the Rust installer).

aidef: Invokes the AI defence minimap analysis tool.
        -s: Specifies the scenario to map (Default = '2p_coh2_resistance')
        -a: Specifies the tool should be applied to all known maps

aipdef: Runs a test on AI defence planner code

repl: The program will enter a repl mode and allow for various inputs.

update: Will update specified elements of the source build.
        -target: Specifies the update target [db, checksum] (Default = 'db')
        -m: Specifies the mod to update, applicable when target=db (Default = 'vcoh')
        -t: Specifies the full path to the tools folder (Default = 'C:\Program Files (x86)\Steam\steamapps\common\Company of Heroes 2 Tools')

```
## Example
An example for compiling a gfx folder for use by the launcher the following command could be executed:
```
coh2-battlegrounds-console -gfxdir portraits
```
Where portraits is the name of the folder containing the .png files to pack into a single .dat file.
## Debug Mode
Some commands such as the `update` command is only available in debug mode. This means the console binary must be compiled with C# debug flags.