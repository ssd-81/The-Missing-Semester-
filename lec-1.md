# introduction and setting up the expectations 

## what it is really about? 
- exposure 
- understand stuff which often is assumed to be already understood. 


## Shell
- shell is the most common interface and has been from the beginning 
- bash is the most common shell. zsh is an extension of bash 
- argument parsing 
` echo hello world // 2 arguments 
` echo "hello world" // same output, but it is one argument 
- escaping (\)
` echo "sagar's shell" 
` echo 'sagar\'s shell'


## commands 
1. man : get description of using any program (man echo) 
2. --help (flag) : shorter version of man 
3. cd (relative paths) 


## how does shell know how to execute a program in the first place 
- the shell itself is a program. it looks up for the programs in the $PATH. 
- the $PATH contains a set of places where the shell will look up for commands to execute. 


## some seriously good commands 
```
grep pattern filename // prints all the lines which contain this pattern


```


```
head -n1 file.name // prints the first line of a file 
tail -n1 file.name // prints the last line of  a file
```

```
awk '{print $1}' filename // this defaults to split rows using space and only prints the first one from each line
```

## pipe (|)
bash allows some pretty interesting design to use output of one command to be used input to another. 

```
ps aux | grep 'vlc*' // lists down all processes which start with vlc
```
