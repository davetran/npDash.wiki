
# npDash Quickstart and Usage Guide
npDash is a web-based tool for the visualisation of genome assemblies in real-time. In its current iteration it is designed to display the output produced by npScarf genome assembler part of the Japsa family of tools.

For npDash depends on japsaJSON which takes the output from npScarf and converts it into a JSON file that can be processed by npDash.

For the purpose of this tutorial we will assume the following:
1. Linux-based OS.
2. JAPSA  will be installed at `~/.usr/local/bin/`. This is Japsa's default install location in Linux.
3. BWA will be installed at `~/bwa/`.
4. The sequence input and output will be stored at `~/data/`

## npDash Setup
1. From `~/` Clone npDash to create `~/npDash`. This should have a initial dataset stored in the assembly.json.

## Setting up npScarf (via Japsa release)
Download the v1.7-02a release for JAPSA at `https://github.com/mdcao/japsa/releases/tag/v1.7-02a`. Note that the latest version (v1.7-05b) is not compatible with npDash/japsaJSON. Extract and install Japsa using the default settings.

Japsa may require the installation of JAVA JDK 8 or above.

We then need to add the `~/.usr/local/bin` directory to **PATH** environment variable. We do this by adding the following lines to the ~/.bashrc file:
```
# Path to japsa
PATH="~/.usr/local/bin/:$PATH"
```

## BWA (Burrows-Wheeler Aligner) Installation
Return to the home directory and clone bwa as follows:

```bash
cd ~
git clone https://github.com/lh3/bwa.git
cd bwa
make
```

If make complains about zlib.h refer to the troubleshooting section.

We will also need to add the `/bwa` directory to the **PATH** environment variable. We do this by adding the following lines to the ~/.bashrc file:
```
# path to bwa
PATH="~/bwa/:$PATH"
```

Alternatively we can use cat:
```bash
cat << EOT >> ~/.bashrc
# path to bwa
PATH="~/bwa/:$PATH"
EOT
```

## Usage - Simulated Real-time Scaffolding

Create the data folder in HOME to store sequencing data:

```shell
cd ~
mkdir data
cd data
```
**Note:** This can be changed to any location. Change the references following as required.

Download the following files:

`Kp13883_ONT.fasta` the Nanopore long reads <*nanopore*>

`Kp13883_spades.fasta` the draft assembly <*draft*>


Here we want to simulate real-time scaffolding using the XXX_ONT.fasta file which contains the whole set of Nanopore long reads. Since these files do not contain a ***timeStamp*** field required by jsa.np.timeEmulate we will need to process the XXX_ONT.fasta file to include this field.

We do this by using **cat** and **awk** as follows:

```shell
cat Kp13883_ONT.fasta | \
awk 'BEGIN{time=0.0}'\
'/channel/ {printf "%s timeStamp=%.2f\n", $0, time; time++}'\
'!/channel/ {print $0}' \
> Kp13883_ONT_time.fasta
```

This will modify the header lines from:

```
>7_channel_107_read_6_template length=2590 2014-10-02 08:56:27
```

To:

```s
>7_channel_107_read_6_template length=2590 2014-10-02 08:56:27 timeStamp=0.00
```

Now that the timestamp has been added; we then sort the sequences based on the ***timeStamp*** field (Not required if the ***timeStamp*** field were added as above):

```shell
jsa.seq.sort -i Kp13883_ONT_time.fasta -o Kp13883_ONT_time_sorted.fasta -sortKey=timeStamp
```

Create the bwa index for the Illumina assembly:

```shell
../bwa/bwa index <*draft*>
```

Run npScarf in real-time mode as follows:

```shell
jsa.np.timeEmulate -scale=100 -i /home/yourusername/data/Kp13883_ONT_time.fasta -output - -key=timeStamp | jsa.np.npscarf --realtime=true --bwaExe=/yourusername/dnxt/bwa/bwa --input=- --seqFile=/home/dnxt/data/Kp13883_spades.fasta --prefix=Kp13883 > log.out 2>&1
```
**Note:** Used absolute paths here for easier troubleshooting.

Note that npScarf is running, now we need to start japsaJSON to convert the Kp13883.out.japsa file to a JSON file that can be processed by npDash.

## japsaJSON Compile and Usage.
### Assumptions
- Compilation using Eclipse

### Requirements
- Eclipse
- Java 8 JDK
- GSON (Downloadable at `https://mvnrepository.com/artifact/com.google.code.gson/gson`)

1. Clone japsaJSON from `https://github.com/davetran/japsaJson`.
2. In the root directory create a `lib` folder.
3. Copy the gson-x.x.x.jar file into the lib folder created above.
4. Open/Import the project into Eclipse.
5. Add the gson-x.x.x.jar to the build path.
6. Export the project as a runnable JAR file to a suitable directory (For example `~/japsaJSON`).

### Using japsaJSON
japsaJSON will start a file watcher that will monitor the `input` director for changes to files with the pattern `*.out.japsa`. If such a change is detected japsaJSON will read the `*.out.japsa` output and produce a `assembly.json`.

japsaJSON can be run from bash using `java -jar japsaJSON.jar i /home/yourusername/data o /home/yourusername/npDash`.
This allow japsaJSON access to the output data at `/home/yourusername/data/` and will create/overwrite the `assembly.json` file at `/home/yourusername/npDash/`.

## Node.js server setup.
At this point the toolchain looks like this: npScarf > japsaJSON`.

Using Firefox, you could run the visualisation locally by opening '~/npDash/npDash.html'. This should result in a working visualisation.

To setup the visualisation as intended as a client-server framework, we instead will use a localhost node.js server to serve the 'assembly.json' file upon request by npDash.

Note for thesis tomcat was used as a server with the idea that npScarf can be run/controlled as a JSP. This was not a good idea on my part. I recommend using something like node.js and using that to spawn process if required for future functionality.

1. Install node.js via a packet manager.
2. Install the http-server package using npm `npm install http-server -g`

To run npDash go to the directory were npDash.html is located (`~/npDash`) and run:
'''
http-server -c-1
'''
This runs the localhost server with cache set to 0.

Take note of the IP address and port given by node.js. This is the localhost URL for npDash.
Entering this address in a browser should result in a working visualisation.