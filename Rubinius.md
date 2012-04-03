[Rubinius](http://rubini.us/)をコードリーディングするときのメモ

## Memo ##

1. Entry Point: [``vm/drivers/cli.cpp``](https://github.com/rubinius/rubinius/blob/master/vm/drivers/cli.cpp)

    ````C
    Environment env(argc, argv);
    env.setup_cpp_terminate();
    env.load_string(var); if getenv("RBX_OPTIONS")
    env.load_conf(path);  if getenv("RBX_OPTFILE")
    env.run_from_filesystem(getenv("RBX_RUNTIME") || global::RBX_RUNTIME);
    ````

2. rubinius::Environment [``vm/environment.cpp``](https://github.com/rubinius/rubinius/blob/master/vm/vm/environment.cpp)
    1. ctor

        ````
        VM::init_stack_size();
        shared = new SharedState(this, config, config_parser);
        root_vm = shared->new_vm();
        state = new State(root_vm);
        ````

## Links ##
- [Blogの記事](http://rubini.us/2011/10/18/contributing-to-rubinius/#code-tour)