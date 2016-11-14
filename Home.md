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
![Main Function](https://cloud.githubusercontent.com/assets/15862689/14590632/b926b1d8-053a-11e6-8020-61f1a78d0d8a.jpg)
   
      +  Interval Info
![Interval Function](https://cloud.githubusercontent.com/assets/15862689/14590631/b91d82de-053a-11e6-811a-898eea9f8669.jpg)
      +  Graph Info
      +  IRQ Info
      +  Syscall Info
      +  Module Info
      +  Creation Info
      +  Preemption Info
      +  Dependency Info



   2.  Function mode
![guider_functionprofiler](https://cloud.githubusercontent.com/assets/15862689/17049409/3ab0988a-5028-11e6-9fab-eb5e9c70732d.jpg)

      +  CPU Info
      +  Mem Info
      +  Heap Info
      +  Block Info


   3.  Top mode
![guider_topmode](https://cloud.githubusercontent.com/assets/15862689/19372410/d4f0d7a6-91f6-11e6-95e6-b17846b6249e.jpg)



   4.  File mode
![guider_fileprofiler](https://cloud.githubusercontent.com/assets/15862689/17049427/47be09cc-5028-11e6-828e-8c03f587b44e.jpg)



