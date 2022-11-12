# Precondition
You must have a basic knowledge of python.

# Custom Introduction
You can customize your own log analysis content through the dictionary `extDataView`.
```
extDataView = {
    #key1          #value1
    'custom_view': {
        #key2  #value2
        filter:custom_Filter,
        #key3    #value3
        rekeylog:custom_log_grep
    },
    ...
    'custom_view_2': {
        filter:custom_Filter_2,
        rekeylog:custom_log_grep_2
    }
}
```
`key1` is the name of the view you want to create.

`value1` consists of two dictionaries.

`key2` is a fixed value.

`value2` is a dictionary composed of log filter.

`key3` is a fixed value.

`value3` is a list composed of regular expression. This list needs to be expanded to automatically analyze the log, and I will update this list when I think about what to do.

The `value2` example is not convenient to show here.

Example of `value3`:
```
#value3
#to be expanded
custom_log_grep = [
    [r'test1=([0-9])'],
    [r'test2=([0-9]), test3=([0-9])'],
    ...
    [r'test4=[0-9])']
]
```
Please make sure the regular expression in the list can correctly identify the log you want through `re.findall()`