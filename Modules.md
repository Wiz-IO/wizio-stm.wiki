# Compiling existing code: TODO

## custom_folder
Simple add folder with source code for compilation
```ini
custom_folder = 
       some_folder        ; from project root, or 
       $PROJECT_DIR/blah  ; or project root, or
       source/folder/path ; from wherever
```


## custom_module 

[Example](https://github.com/Wiz-IO/wizio-stm/blob/main/examples/TEST-VIRTUAL/md-freertos.py)
```ini
custom_module = $PROJECT_DIR/md-freertos.py = ARM_CM3
```