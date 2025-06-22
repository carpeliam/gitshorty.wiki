# Usage
```
NAME:
   sc - command-line client for Shortcut

USAGE:
   sc [global options] command [command options]

VERSION:
   0.0.4

COMMANDS:
   browse   open story associated with current branch in web browser
   clean    delete local branches associated with delivered stories
   tasks    display tasks associated with the current branch's story
   mywork   display branches associated with the current user's stories
   help, h  Shows a list of commands or help for one command

GLOBAL OPTIONS:
   --api-token value  API Token to use with Shortcut API [$SHORTCUT_API_TOKEN]
   --verbose, -V      enable verbose logging (default: false)
   --help, -h         show help
   --version, -v      print the version
```

## Browse
```
NAME:
   sc browse - open story associated with current branch in web browser

USAGE:
   sc browse [command options]

OPTIONS:
   --help, -h  show help
```

## Clean
```
NAME:
   sc clean - delete local branches associated with delivered stories

USAGE:
   sc clean [command options]

OPTIONS:
   --confirm, -c, -y  auto-confirm deletion, without prompting (default: false)
   --dry-run          print out branches that would be deleted (default: false)
   --local            delete local branches (default: true)
   --remote           delete remote branches (default: false)
   --help, -h         show help
```

## Tasks
```
NAME:
   sc tasks - display tasks associated with the current branch's story

USAGE:
   sc tasks [command options]

OPTIONS:
   --interactive  check tasks off as you complete them (default: true)
   --help, -h     show help
```

## My Work
```
NAME:
   sc mywork - display branches associated with the current user's stories

USAGE:
   sc mywork [command options]

OPTIONS:
   --help, -h  show help
```