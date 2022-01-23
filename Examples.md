`shadowclone.py`

The syntax is heavily inspired (read copied ;)) from `fleex scan` so if you are familiar with fleex, you'd have no problem instantly switching to shadowclone.

```bash
⚡ python shadowclone.py -h
usage: cloudcli.py [-h] -i INPUT [-s SPLITNUM] [-o OUTPUT] -c COMMAND

optional arguments:
  -h, --help            show this help message and exit
  -i INPUT, --input INPUT
  -s SPLITNUM, --split SPLITNUM
                        Number of lines per chunk of file
  -o OUTPUT, --output OUTPUT
  -c COMMAND, --command COMMAND
                        command to execute

```

`-i` or `--input` -> is the path to your input file on your local machine. (Required)

`s` or `--split` -> number of lines to keep per chunk of input file. Default=1000 (Optional)

`-o` or `--output` -> write output to file. Default=stdout (Optional)

`c` or `--command` ->  Command to execute on the cloud. It takes a special placeholder `{INPUT}` which will be replaced by a chunk of input file dynamically (Required)

See examples below to get a better understanding

httpx
```bash
python shadowclone.py -i <SUBDOMAINS FILE> --split 100 -o <OUTPUT FILE> -c "/go/bin/httpx -l {INPUT}"
```

ffuf 
```bash
python shadowclone.py -i <WORDLIST FILE> --split 300 -o <OUTPUT FILE> -c "/go/bin/ffuf -u https://www.example.com/FUZZ -w {INPUT} -s -ac"
```

nuclei
```bash
python shadowclone.py -i <WEB DOMAINS FILE> --split 100 -o <OUTPUT FILE> -c "/go/bin/nuclei -l {INPUT} -t /nuclei-templates/technologies/tech-detect.yaml"
```

puredns resolve
```bash
python shadowclone.py -i <SUBDOMAINS FILE> --split 100 -o <OUTPUT FILE> -c "/go/bin/puredns resolve {INPUT} --resolvers /function/resolvers.txt"
```