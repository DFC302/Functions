### Run HTTPX in parrellel
```
httpxx() {
    # Silence update check
    ~/go/bin/httpx -up > /dev/null 2>&1

    # We use 'printf %s\\n {}' to turn the space-separated batch 
    # from parallel back into a line-by-line list for httpx stdin
    parallel -j 10 -N 500 --ungroup "printf '%s\n' {} | ~/go/bin/httpx \
        -silent -ip -sc -cl -title -server -td -fr -vhost \
        -timeout 10 -threads 50 \
        -H 'User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64)'"
}
```
