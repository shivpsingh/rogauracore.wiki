Welcome to the rogauracore wiki!

# Shell Functions

## Initialise keyboard

```bash
klinit() {
    ROG="$(which rogauracore)"
    
    if [[ $ROG ]];
    then
        $ROG initialize_keyboard
    else
        echo "ERROR: rogauracore is not installed or in path"
    fi
}

kloff() {
    klinit
    
    ROG="$(which rogauracore)"
    $ROG brightness 0
}

klon() {
    klinit

    ROG="$(which rogauracore)"
    $ROG brightness 3
}
```