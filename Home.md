Welcome to guider wiki!



- what is guider?




- how to use




- options
>
        [mode]
                    [thread mode]
                top [top mode]
                -y  [system mode]
                -f  [function mode]
                -m  [file mode]
        [record|top]
                -s [save_traceData:dir|file]
                -S [sort_output:c(pu),m(em),b(lock),w(fc)]
                -u [run_inBackground]
                -c [wait_forSignal]
                -e [enable_options:i(rq)|m(em)|f(utex)|g(raph)|p(ipe)|w(arning)|t(hread)|r(eset)|d(isk)]
                -d [disable_options:c(pu)|b(lock)|u(user)]
                -r [record_repeatData:interval,count]
                -b [set_bufferSize:kb(record)|10b(top)]
                -w [trace_threadDependency]
                -t [trace_syscall:syscallNums]
        [analysis]
                -o [set_dirOfOutputFile:dir]
                -a [show_allInfo]
                -i [set_interval:sec]
                -w [show_threadDependency]
                -p [show_preemptInfo:tids]
                -l [input_addr2linePath:path]
                -j [input_targetRootPath:dir]
                -q [make_taskchain]
        [common]
                -g [filter_specificGroup:comms|tids]
                -A [set_arch:arm|x86|x64]
>



- thread mode
![Main Function](https://cloud.githubusercontent.com/assets/15862689/14590632/b926b1d8-053a-11e6-8020-61f1a78d0d8a.jpg)



- interval info
![Interval Function](https://cloud.githubusercontent.com/assets/15862689/14590631/b91d82de-053a-11e6-811a-898eea9f8669.jpg)



- function mode
![guider_functionprofiler](https://cloud.githubusercontent.com/assets/15862689/17049409/3ab0988a-5028-11e6-9fab-eb5e9c70732d.jpg)



- file mode
![guider_fileprofiler](https://cloud.githubusercontent.com/assets/15862689/17049427/47be09cc-5028-11e6-828e-8c03f587b44e.jpg)



- top mode
![guider_topmode](https://cloud.githubusercontent.com/assets/15862689/19372410/d4f0d7a6-91f6-11e6-95e6-b17846b6249e.jpg)