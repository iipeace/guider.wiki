Welcome to guider wiki!



- What is guider?
``````````````````````````````````````````
Are you struggle to improve system performance or to find root cause that makes system abnormal?   
Guider is made to measure system resource usage and to give user hints to improve system performance.   
You can profile resource usage of thread, process, function with this tool.   

Guider pursues three characteristics.
1. easy to use: just run without install or setting
2. measure correct: measure time in ms and size in MB/KB
3. integrate functions: show cpu / memory / disk usage per thread / process / function (user/kernel)
``````````````````````````````````````````



- How to use
``````````````````````````````````````````
``````````````````````````````````````````




- Options
``````````````````````````````````````````
[mode]
        [thread]  
    top [top]  
    -y  [system]  
    -f  [function]  
    -F  [file]  

[record|top]  
    -e  [enable_optionsPerMode:bellowCharacters]  
          [top] {t(hread)|d(isk)}  
          [function] {m(em)|b(lock)|h(eap)|p(ipe)}  
          [thread] {m(em)|b(lock)|i(rq)|p(ipe)|r(eset)|g(raph)|f(utex)}  
    -d  [disable_optionsPerMode:bellowCharacters]  
          [function] {c(pu)|u(user)}  
    -s  [save_traceData:dir/file]  
    -S  [sort_output:c(pu)/m(em)/b(lock)/w(fc)]  
    -u  [run_inBackground]  
    -W  [wait_forSignal]  
    -R  [record_repeatedly:interval,count]  
    -b  [set_bufferSize:kb]  
    -D  [trace_threadDependency]  
    -t  [trace_syscall:syscalls]  

[analysis]  
    -o  [save_outputData:dir]  
    -a  [show_allInfo]  
    -i  [set_interval:sec]  
    -p  [show_preemptInfo:tids]  
    -l  [input_addr2linePath:file]  
    -r  [input_targetRootPath:dir]  
    -q  [make_taskchain]

[common]  
    -g  [filter_specificGroup:comms|tids]  
    -A  [set_arch:arm|x86|x64]  
    -c  [set_customEvent:event:filter]  
    -v  [verbose]  
``````````````````````````````````````````
>>>


- Mode

   1.  Thread mode
   
      +  Interval Info
      +  Graph Info
      +  IRQ Info
      +  Syscall Info
      +  Module Info
      +  Creation Info
      +  Preemption Info
      +  Dependency Info



   2.  Function mode

      +  CPU Info
      +  Mem Info
      +  Heap Info
      +  Block Info


   3.  Top mode



   4.  File mode



   5.  System mode


