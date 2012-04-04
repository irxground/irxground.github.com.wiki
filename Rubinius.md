[Rubinius](http://rubini.us/)をコードリーディングするときのメモ

- [document](http://rubini.us/doc/en)
- [blog: contributing to rubinius](http://rubini.us/2011/10/18/contributing-to-rubinius/#code-tour)

## Memo ##

1. Entry Point: [``vm/drivers/cli.cpp``](https://github.com/rubinius/rubinius/blob/master/vm/drivers/cli.cpp)

    ````C
    Environment env(argc, argv);
    env.load_string(var); if getenv("RBX_OPTIONS")     // -> config_parser.import_many(str);
    env.load_conf(path);  if getenv("RBX_OPTFILE")     // -> config_parser.import_stream(stream);
    env.run_from_filesystem(getenv("RBX_RUNTIME") || global::RBX_RUNTIME);
    ````

2. rubinius::Environment [``vm/environment.cpp``](https://github.com/rubinius/rubinius/blob/master/vm/environment.cpp)
    1. [ctor](https://github.com/rubinius/rubinius/blob/master/vm/environment.cpp#L65)

        ````
        VM::init_stack_size();
        shared = new SharedState(this, config, config_parser);
        root_vm = shared->new_vm();
        state = new State(root_vm);
        ````

    2. [run_from_filesystem](https://github.com/rubinius/rubinius/blob/master/vm/environment.cpp#L708)

        ````
        state->vm()->set_root_stack(reinterpret_cast<uintptr_t>(&i),
                                VM::cStackDepthMax);
        state->vm()->initialize_as_root();
        state->vm()->initialize_config();
        load_kernel(root);    // -> run_file(root + "/alpha.rbc");
        run_file(root + "/loader.rbc");
        state->vm()->thread_state()->clear();
        ````

        ````
        Object* loader = G(rubinius)->get_const(state, state->symbol("Loader"));
        OnStack<1> os(state, loader);
        Object* inst = loader->send(state, 0, state->symbol("new"));
        OnStack<1> os2(state, inst);
        inst->send(state, 0, state->symbol("main"));
        ````

    - ここまで読んでのTODO:
        - State クラス
            [``hpp``](https://github.com/rubinius/rubinius/blob/master/vm/state.hpp)
            [``cpp``](https://github.com/rubinius/rubinius/blob/master/vm/state.cpp)
        - VM クラス
            [``hpp``](https://github.com/rubinius/rubinius/blob/master/vm/vm.hpp)
            [``cpp``](https://github.com/rubinius/rubinius/blob/master/vm/vm.cpp)
        - OnStack クラス --- GCされないようにするためっぽい
            [``hpp``](https://github.com/rubinius/rubinius/blob/master/vm/on_stack.hpp)

