# Windows Agents

### C# 

The C# Agent features a verbose command set for multiple execution methods 
and environmental operations such as token management and execute assembly. 

#### Command Set
```
Agent
······································································································
delay                 Change the sleep and jitter to alter the check_in interval.

Enumeration
······································································································
dir                   List the contents and properties of a directory.
hostname              Retrieve the hostname of the machine.
os                    Retrieve the operating system's product and build information.
ps                    Retrieves current process information.
whoami                Retrieve the username of the user.

Execution
······································································································
cmd                   Execute a command.
execute_assembly      Executes a .NET assembly with reflection

Files
······································································································
download              Download a remote file.
upload                Uploads a file to the remote machine.

Tokens
······································································································
get_token             Retrieve the identity of the impersonated token.
make_token            Impersonate a user's token.
rev2self              Drops all impersonated tokens.
steal_token           Impersonate a processes token.
```

### JScript

The JScript Agent features a simple command set for basic system enumeration and proof of access. 

#### Command Set
```
Agent
······································································································
delay                 Change the sleep and jitter to alter the check_in interval.

Enumeration
······································································································
dir                   List the contents and properties of a directory.
hostname              Retrieve the hostname of the machine.
os                    Retrieve the operating system's product and build information.
whoami                Retrieve the username of the user.

Execution
······································································································
cmd                   Execute a command.

Files
······································································································
delfile               Delete a file.
download              Download a remote file.
upload                Uploads a file to the remote machine.
```