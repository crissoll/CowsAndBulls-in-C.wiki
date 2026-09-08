Removing all hidden state is difficult!

In the process of doing so I am also fixing many things I left that I already knew would cause me pain
## Graceful Recovering
First of all, I am starting removing useless "graceful recovery" patterns: you can't recover from a malloc failure, if you got to that point your OS has bigger problems than Cows and Bulls :-D
## "extra_io_warning"
Also, since extra_io_warning, my main debug log system, is stateful I had to make it have a "session" argument; that meant increasing its abstraction level, and so I had to remove it from some lower level functions like "write_to_input_buffer". Obviously it was a little tricky to do, because I wanted to keep most of the debug logs, but it solved an issue i had already noticed: I was giving some functions too many responsibilities. 
For example, before my changes the beginning of write_to_input_buffer looked like this:
```c
InputStatus write_to_input_buffer(CAB_IOBuffer* input_buffer,
                                  const char* input_string) {
    if (input_string == NULL) {
        extra_io_warning(
            "write_to_input_buffer: tried adding NULL string to input_buffer; "
            "no input will be added\n");
        return INPUT_ERROR;
    }
    if (input_buffer == NULL) {
        extra_io_warning("write_to_input_buffer: NULL input_buffer\n");
        return INPUT_ERROR;
    }
    if (cab_io_buffer__is_initialized(*input_buffer) == false) {
        cab_io_buffer__init(input_buffer);
        if (cab_io_buffer__is_initialized(*input_buffer) == false) {
            extra_io_warning(
                "write_to_input_buffer: failed to initialize input_buffer\n");
            return INPUT_ERROR;
        }
    }

    if (cab_get_setting(STG_Debug_LogInput)) {
        extra_io_warning("[user]> %s", input_string);
    }
    ...

```
(see original ~sin~ code [here](https://github.com/crissoll/CowsAndBulls-in-C/blob/f5a4b3602e2fca19999b3296e708632eead94420/src/io/cab_input_internal.c/schema.sql#L16-L40)
)
first of all I want to point out that for a function named "write_to_input_buffer" there is a lot going on.
there are, in order:
1. argument validity check (input_buffer == NULL, input_string == NULL);
2. initialization of input_buffer if its not yet initialized;
3. conditional debug logging of input_string;
4. input buffer writing, in the hidden part.

apart from 4, that is the actual intent of the function:
- 1. is important, but the function could simply return without logging anything, and the caller could take responsibility of it, specially considering that logging means having hidden state (the log file and/or its path);
- 2. is quite strange, I removed it since it seems a little too pessimistic as an estimation;
- 3. is ok, but could be moved to the caller function; also, both `cab_get_setting` and `extra_io_warning` have hidden state 

after some tinkering I ended up with a much slimmer function:

```c
InputStatus write_to_input_buffer(CAB_IOBuffer* input_buffer,
                                  const char* input_string) {
    if (input_string == NULL) {
        return INPUT_ERROR;
    }
    if (input_buffer == NULL) {
        return INPUT_ERROR;
    }
    ...
```

and the caller function, before a simple wrapper, was changed from
```c
InputStatus cab_input(CabSession* session, const char* input_string) {
    if (session == NULL || session->input_buffer == NULL) {


        return INPUT_ERROR;
    }
    return write_to_input_buffer(session->input_buffer, input_string);
```
to 
```c
InputStatus cab_input(CabSession* session, const char* input_string) {
    if (session == NULL || session->input_buffer == NULL) {
        extra_io_warning(session, "cab_input: NULL input_buffer\n");

        return INPUT_ERROR;
    }

    if (input_string == NULL) {
        extra_io_warning(session,
                         "cab_input: tried adding NULL string to input_buffer; "
                         "no input will be added\n");
        return INPUT_USAGE_ERROR;
    }

    if (cab_session__get_setting(*session, STG_Debug_LogInput)) {
        extra_io_warning(session, "[user]> %s", input_string);
    }

    InputStatus status =
        write_to_input_buffer(session->input_buffer, input_string);

    switch (status) {
        case INPUT_STRING_TOO_LONG:
            extra_io_warning(session, "Input String Too Long!\n");
            break;
        case INPUT_SUCCESS:
            break;
        case INPUT_ERROR:
        case INPUT_USAGE_ERROR:
            extra_io_warning(session, "cab_input: unexpected error");
    }
    return status;
}
```
its still a lot, but its much cleaner!

## 