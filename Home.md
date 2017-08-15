Welcome to guider wiki!



- What is guider?
``````````````````````````````````````````
Do you struggle to improve system performance or to find root cause that makes system abnormal?   
Guider is made to measure amount of system resource usage and to trace system behavior.   
You can analyze your performance issues effectively with this tool.   

Guider pursues three characteristics as bellow.
1. easy to use: just run without installation or setting
2. measure correctly: time in ms, size in MB
3. integrate features: show as much information as possible

Document are available.
- Introducing guider (https://github.com/iipeace/guider/files/1149974/guider_20170715.pdf)
- Introducing guider (http://events.linuxfoundation.org/sites/events/files/slides/guider_20170715.pdf)
``````````````````````````````````````````



- How to use
``````````````````````````````````````````
Input command as bellow to start accurate profiling in thread mode
# guider.py record 

Input command as bellow to start realtime profiling in top mode
$ guider.py top 

Input "Ctrl + c" key to finish profiling 

Input command as bellow to see more examples
$ guider.py -h -a
``````````````````````````````````````````




- Options
``````````````````````````````````````````
[record mode]
    top        [top]
    record     [thread]
    record -y  [system]
    record -f  [function]
    record -F  [file]
    view       [page]
[control mode]
    list
    start|stop|send [pid]
[record options]
    -e  [enable_optionsPerMode:bellowCharacters]
          [function] {m(em)|b(lock)|h(eap)|p(ipe)|g(raph)}
          [thread]   {m(em)|b(lock)|i(rq)|l(og)|n(et)|p(ipe)|r(eset)|g(raph)|f(utex)}
          [top]      {t(hread)|d(isk)|w(fc)|W(chan)|s(tack)|m(em)|I(mage)|g(raph)|r(eport)|f(ile)}
    -d  [disable_optionsPerMode:bellowCharacters]
          [thread]   {c(pu)}
          [function] {c(pu)|u(ser)}
          [top]      {r(ss)|v(ss)}
    -s  [save_traceData:dir/file]
    -S  [sort_output:c(pu)/m(em)/b(lock)/w(fc)/p(id)/n(ew)/r(untime)]
    -u  [run_inBackground]
    -W  [wait_forSignal]
    -R  [record_repeatedly:interval,count]
    -b  [set_bufferSize:kb]
    -D  [trace_threadDependency]
    -t  [trace_syscall:syscalls]
    -T  [set_fontPath]
    -H  [set_functionDepth]
    -j  [set_reportPath:dir]
    -U  [set_userEvent:name:func|addr:file]
    -K  [set_kernelEvent:name:func|addr{:%reg/argtype:rettype}]
    -C  [set_commandScriptPath:file]
    -w  [set_customRecordCommand:BEFORE|AFTER|STOP:file:value]
    -x  [set_addressForLocalServer:{ip:}port]
    -X  [set_requestToRemoteServer:{req@ip:port}]
    -N  [set_addressForReport:req@ip:port]
    -n  [set_addressForPrint:ip:port]
    -m  [set_objdumpPath:file]
[analysis options]
    -o  [save_outputData:dir]
    -P  [group_perProcessBasis]
    -p  [show_preemptInfo:tids]
    -l  [set_addr2linePath:files]
    -r  [set_targetRootPath:dir]
    -I  [set_inputValue:file|addr]
    -q  [configure_taskList]
    -L  [convert_textToImage]
[common options]
    -a  [show_allInfo]
    -Q  [print_allRows]
    -i  [set_interval:sec]
    -g  [set_filter:comms|tids{:file}]
    -A  [set_arch:arm|x86|x64]
    -c  [set_customEvent:event:filter]
    -E  [set_errorLogPath:file]
    -v  [verbose]
``````````````````````````````````````````
>>>


- Mode

   1.  Thread mode    
       ``````````````````````````````````````````
       [Thread Info] [ Elapsed: 2.050 ] [ Start: 2849868.198 ] [ Running: 112 ] [ CtxSwc: 3357 ] [ LogSize: 4054 KB ] [ Unit: Sec/MB/NR ]
       ==========================================================================================================================================================
       __________Thread Info___________|_____________CPU Info______________|______SCHED Info______|________BLOCK Info________|_____________MEM Info_____________|
                                       |                                   |                      |                          |                                  |
                   Name(  Tid/  Pid)|LF|Usage(    %)|Delay(  Max)|Pri| IRQ |  Yld| Lose|Steal| Mig| Read( MB/  Cnt)|WCnt( MB)| Sum(Usr/Buf/Ker)|Rcl|Wst|DRcl(Nr)|
       ==========================================================================================================================================================
       # CPU: 12

                 CORE/0(-----/-----)|--| 0.00(  0.1)| 0.00( 0.00)|  0| 0.00|    7|    -|    -|   -| 0.00(  0/    1)|   0(  0)|   0(  0/  0/  0)|  0|  0|0.00( 0)|
                 CORE/1(-----/-----)|--| 0.00(  0.1)| 0.10( 0.00)|  0| 0.00|  147|    -|    -|   -| 0.00(  0/    0)|   0(  0)|   0(  0/  0/  0)|  0|  0|0.00( 0)|
                 CORE/2(-----/-----)|--| 0.00(  0.1)| 0.16( 0.00)|  0| 0.00|  211|    -|    -|   -| 0.00(  0/    0)|   0(  0)|   0(  0/  0/  0)|  0|  0|0.00( 0)|
                 CORE/3(-----/-----)|--| 0.00(  0.1)| 0.11( 0.00)|  0| 0.00|  181|    -|    -|   -| 0.00(  0/    0)|  32(  0)|   0(  0/  0/  0)|  0|  0|0.00( 0)|
                 CORE/4(-----/-----)|--| 0.00(  0.1)| 0.11( 0.00)|  0| 0.00|  232|    -|    -|   -| 0.00(  0/    0)|   0(  0)|   0(  0/  0/  0)|  0|  0|0.00( 0)|
                 CORE/5(-----/-----)|--| 0.30( 14.8)| 0.18( 0.00)|  0| 0.00|  179|    -|    -|   -| 1.26(  6/  495)|  19(  0)|  61( 57/  0/  3)|  0|  0|0.00( 0)|
                 CORE/6(-----/-----)|--| 0.00(  0.0)| 0.35( 0.00)|  0| 0.00|   57|    -|    -|   -| 0.00(  0/    0)|   0(  0)|   0(  0/  0/  0)|  0|  0|0.00( 0)|
                 CORE/7(-----/-----)|--| 0.00(  0.0)| 0.60( 0.00)|  0| 0.00|  100|    -|    -|   -| 0.00(  0/    0)|   0(  0)|   0(  0/  0/  0)|  0|  0|0.00( 0)|
                 CORE/8(-----/-----)|--| 0.00(  0.0)| 0.44( 0.00)|  0| 0.00|   59|    -|    -|   -| 0.00(  0/    0)|   0(  0)|   0(  0/  0/  0)|  0|  0|0.00( 0)|
                 CORE/9(-----/-----)|--| 0.00(  0.0)| 1.94( 0.00)|  0| 0.00|   37|    -|    -|   -| 0.00(  0/    0)|   0(  0)|   0(  0/  0/  0)|  0|  0|0.00( 0)|
                CORE/10(-----/-----)|--| 0.07(  3.4)| 0.00( 0.00)|  0| 0.00|    2|    -|    -|   -| 0.00(  0/    0)|   0(  0)|   0(  0/  0/  0)|  0|  0|0.00( 0)|
                CORE/11(-----/-----)|--| 0.00(  0.0)| 2.05( 0.00)|  0| 0.00|   39|    -|    -|   -| 0.00(  0/    0)|   0(  0)|   0(  0/  0/  0)|  0|  0|0.00( 0)|

       ----------------------------------------------------------------------------------------------------------------------------------------------------------
       # Hot: 4

               synergyc( 3604/ 3602)|  | 0.17(  8.5)| 0.00( 0.00)|  0| 0.00|    3|   14|    3|   0| 0.00(  0/    0)|   0(  0)|   0(  0/  0/  0)|  0|  0|0.00( 0)|
        arm-starfish-li(16087/16087)|  | 0.13(  6.3)| 0.00( 0.00)|  0| 0.00|    0|   20|  157|   4| 1.26(  6/  496)|   0(  0)|  61( 57/  0/  3)|  0|  0|0.00( 0)|
                 guider(16088/16088)|  | 0.07(  3.4)| 0.00( 0.00)|R90| 0.00|    2|    0|    2|   0| 0.00(  0/    0)|   0(  0)|   0(  0/  0/  0)|  0|  0|0.00( 0)|

       ----------------------------------------------------------------------------------------------------------------------------------------------------------

       ``````````````````````````````````````````
       
       This is a main output in thread mode.    
       User can analyze resource usage of threads accurately.    

       [CPU Info] section includes bellow information.    
       >Usage: cpu time(ms) that a thread has been running    
       >Delay: total time(ms) that a thread has been being preempted    
       >Pri: highest priority that a thread has been running at    
       >IRQ: cpu time(ms) that a thread has been running in interupt context    

       [SCHED Info] section includes bellow information.    
       >Yld: yield number    
       >Lose: preempted number    
       >Steal: preemption number    
       >Mig: migration number    

       [BLOCK Info] section includes bellow information.    
       >Read: total time(ms) that a thread has been being blocked for disk read    
       >MB: total size(MB) that a thread has been reading from disk    
       >Cnt: total number that a thread has been reading from disk    
       >WCnt: total number that a thread has been writing to disk    
       >MB: total size(MB) that a thread has been writing to disk    

       [MEM Info] section includes bellow information.    
       >Sum: total size(MB) that a thread has been allocating to memory(PAGE)    
       >Usr: user-space size(MB) that a thread has been allocating to memory(PAGE)    
       >Buf: page cache size(MB) that a thread has been allocating to memory(PAGE)   
       >Ker: kernel-space size(MB) that a thread has been allocating to memory(PAGE)    
       >Rcl: total size(MB) that a thread has been being reclaimed by other threads    
       >Wst: wasting size(MB) that a thread has been allocating to memory(PAGE) in kernel space    
       >Drcl(Nr): total time(ms) and number that a thread has been reclaiming directly    

      +  Interval Info [-i option]    
          ``````````````````````````````````````````
          [Thread Interval Info] [ Unit: 1 Sec ]
          ==========================================================================================================================================================
                      Name(  Tid/  Pid):   1   2  2.05
          ==========================================================================================================================================================
          # Total(%/MB/Cnt)

                    CORE/0(    0/-----):   0   0   0
                    CORE/1(    0/-----):   0   0   0
                    CORE/2(    0/-----):   0   0   0
                    CORE/3(    0/-----):   0   0   0
                    CORE/4(    0/-----):   0   0   0
                    CORE/5(    0/-----):  20   8   5
                    CORE/6(    0/-----):   0   0   0
                    CORE/7(    0/-----):   0   0   0
                    CORE/8(    0/-----):   0   0   0
                    CORE/9(    0/-----):   0   0   0
                   CORE/10(    0/-----):   6   0   0
                   CORE/11(    0/-----):   0   0   0

                       MEM(    0/-----):  15  44   1

                    BLK_RD(    0/-----):   3   3   0
                    BLK_WR(    0/-----):   0   0   0

          ----------------------------------------------------------------------------------------------------------------------------------------------------------
          # CPU(%)

                  synergyc( 3604/ 3602):  17   0   0
           arm-starfish-li(16087/16087):   4   8   5
                    guider(16088/16088):   6   0   0
                  KnottyUI(15896/15896):   0   0   0

          ----------------------------------------------------------------------------------------------------------------------------------------------------------
          # Delay(%)

           arm-starfish-li(16087/16087):   0   0   0

          ----------------------------------------------------------------------------------------------------------------------------------------------------------
          # MEM(MB)

           arm-starfish-li(16087/16087):  15  44   1
                    guider(16088/16088):   0   0   0

          ----------------------------------------------------------------------------------------------------------------------------------------------------------
          # BLK_RD(MB)

           arm-starfish-li(16087/16087):   3   3   0
           Plex Media Serv( 2965/ 2956):   0   0   0

          ----------------------------------------------------------------------------------------------------------------------------------------------------------
          # BLK_WR(MB)

           Plex Media Serv( 2965/ 2956):   0   0   0

          ----------------------------------------------------------------------------------------------------------------------------------------------------------
          ``````````````````````````````````````````

          This is interval output about resource usage in thread mode.    
          User can analyze resource usage of threads in each specific seconds.    

      +  Graph Info [-i -e g option]    
          ![guider_interval](https://cloud.githubusercontent.com/assets/15862689/23349234/a6894a6a-fcf4-11e6-911f-7d2df9e1d571.png)    
          This is graphical output about resource usage in thread mode.    
          User can analyze resource usage of threads in graphical image.    

      +  IRQ Info  [-a -e i option]   
          ``````````````````````````````````````````
          [Thread IRQ Info]
          ==========================================================================================================================================================
                IRQ       (                             Name                             ):    Count       Usage     ProcMax    ProcMin    InterMax   InterMin
          ==========================================================================================================================================================
          # IRQ(9) / Total( 0.004) / Cnt(1226)

                    irq/88(                             ahci                             ):          527  0.001570   0.000013   0.000002   0.035694   0.000010
                    irq/90(                             eth0                             ):            6  0.000010   0.000002   0.000001   0.879542   0.000073
                    irq/92(                           nouveau                            ):           35  0.000535   0.000024   0.000014   0.016661   0.001491
                 softirq/1(                            TIMER                             ):           85  0.000118   0.000005   0.000001   0.231687   0.000002
                 softirq/3(                            NET_RX                            ):            6  0.000084   0.000033   0.000001   0.879542   0.000073
                 softirq/4(                            BLOCK                             ):          527  0.001180   0.000019   0.000001   0.035696   0.000010
                 softirq/7(                            SCHED                             ):           24  0.000050   0.000014   0.000001   0.231684   0.007992
                 softirq/8(                           HRTIMER                            ):            1  0.000004   0.000004   0.000004   0.000000   0.000000
                 softirq/9(                             RCU                              ):           15  0.000006   0.000001   0.000000   0.299594   0.003970

          ----------------------------------------------------------------------------------------------------------------------------------------------------------
          ``````````````````````````````````````````

          This is output about interrupt details in thread mode.    

      +  Syscall Info [-t option]    
          ``````````````````````````````````````````
          [Thread Syscall Info]
          ==========================================================================================================================================================
                      Name( Tid)    Syscall     SysId        Usage       Count           Min             Max             Avg
          ==========================================================================================================================================================
           Chrome_ChildIOT(4264)
                              sys_recvmsg          47        0.000           2      0.000002        0.000010        0.000006
                                sys_futex         202        0.000           1      0.000010        0.000010        0.000010
                               sys_gettid         186        0.000           1      0.000001        0.000001        0.000001
                           sys_epoll_wait         232        0.000           2      0.000000        0.000001        0.000000
          ----------------------------------------------------------------------------------------------------------------------------------------------------------
           Chrome_IOThread(3735)
                              sys_sendmsg          46        0.000           1      0.000015        0.000015        0.000015
                                 sys_read           0        0.000           2      0.000001        0.000011        0.000006
                            sys_epoll_ctl         233        0.000           2      0.000001        0.000009        0.000005
                           sys_epoll_wait         232        0.000           2      0.000001        0.000001        0.000001
          ----------------------------------------------------------------------------------------------------------------------------------------------------------
           Plex DLNA Serve(23531)
                                sys_futex         202        1.100          47      0.000001        0.099949        0.023407
          ----------------------------------------------------------------------------------------------------------------------------------------------------------
          ``````````````````````````````````````````
          ``````````````````````````````````````````
          [Thread Syscall History]
          ==========================================================================================================================================================
                      Name( Tid)        Time        Diff     Type            Syscall     SysId  Core      Return    Parameter
          ==========================================================================================================================================================
                    guider(13089)   0.005889    0.000000     exit          sys_write         1    11           1    -
                    guider(13089)   0.005892    0.000002     both          sys_close         3    11           0    (3, 7f4f84292000, 7f4f84293000, 4f43e0, 252e7a0, 7f4f84267740)
                    guider(13089)   0.005897    0.000007     both         sys_munmap        11    11           0    (7f4f84292000, 1000, 0, 4f43e0, 252e7a0, 7f4f84267740)
                    guider(13089)   0.005924    0.000013     both           sys_open         2    11          -2    (1f83f20, 241, 1b6, 91a870, 208d106, 240)
                    guider(13089)   0.005981    0.000011     both           sys_open         2    11           3    (1f83f20, 241, 1b6, 91a870, 208d106, 240)
                    guider(13089)   0.005994    0.000001     both          sys_fstat         5    11           0    (3, 7ffdf528fa60, 7ffdf528fa60, 1, 0, 240)
                    guider(13089)   0.005998    0.000000     both          sys_fstat         5    11           0    (3, 7ffdf528fa70, 7ffdf528fa70, d, 252e7a0, 7f4f84215414)
                    guider(13089)   0.005999    0.000004     both           sys_mmap         9    11    139979496431616 (0, 1000, 3, 22, ffffffff, 0)
                    guider(13089)   0.006009    0.000183     both          sys_write         1    11           1    (3, 7f4f84292000, 1, 4f43e0, 252e7a0, 7f4f84267740)
                    guider(13089)   0.006194    0.000001     both          sys_close         3    11           0    (3, 7f4f84292000, 7f4f84293000, 4f43e0, 252e7a0, 7f4f84267740)
                    guider(13089)   0.006198    0.000007     both         sys_munmap        11    11           0    (7f4f84292000, 1000, 0, 4f43e0, 252e7a0, 7f4f84267740)
                    guider(13089)   0.006222    0.000012     both           sys_open         2    11           3    (1f83f20, 241, 1b6, 91a870, 208d106, 240)
                    guider(13089)   0.006235    0.000001     both          sys_fstat         5    11           0    (3, 7ffdf528fa60, 7ffdf528fa60, 1, 0, 240)
                    guider(13089)   0.006239    0.000000     both          sys_fstat         5    11           0    (3, 7ffdf528fa70, 7ffdf528fa70, d, 252e7a0, 7f4f84215414)
          ``````````````````````````````````````````

          This is output about system call details in thread mode.    

      +  Module Info [-a option]    
          ``````````````````````````````````````````
          [Thread Module Info]
          ==========================================================================================================================================================
          _Type_|_Time_|_____Module_____|__Thread Name___( Tid )|Elapsed|
          ==========================================================================================================================================================
           FREE | 1.892|    psmouse     |           rmmod(13336)|
           LOAD | 3.525|    psmouse     |          insmod(13339)|  0.003|
           FREE | 5.545|    psmouse     |           rmmod(13342)|

          ----------------------------------------------------------------------------------------------------------------------------------------------------------
          ``````````````````````````````````````````

          This is output about kernel module details in thread mode.    

      +  Creation Info [-a option]    
          ``````````````````````````````````````````
          [Thread Creation Info] [Alive: +] [Die: -] [CreatedTime: //] [ChildCount: ||] [CpuUsage: <>] [WaitTimeForChilds: {}] [WaitTimeOfParent: []]
          ==========================================================================================================================================================
          + Plex DLNA Serve(3249) <0.001> |2|
               - Plex(13345) /4.641/ <0.002> |1|
                    - Plex(13346) /6.643/ <0.004>
               + Plex(13348) /6.707/ <0.000>
          + Plex DLNA Serve(3243) <0.000> |3|
               - Plex(13343) /6.138/ <0.000>
               - Plex(13344) /6.138/ <0.000>
               - Plex(13347) /6.694/ <0.001>
          + systemd-udevd(449) <0.002> |2|
               + systemd-udevd(13337) /1.892/ <0.001>
               + systemd-udevd(13338) /1.893/ <0.001>
          + bash(27395) <0.010> |4|
               - rmmod(13336) /0.392/ <0.002>
               - insmod(13339) /2.018/ <0.010>
               - rmmod(13342) /4.045/ <0.002>
               + guider(13349) /6.441/ <0.104>
          + kthreadd(2) <0.000> |2|
               - kthreadd(13340) /3.525/ <0.000>
               + kthreadd(13341) /3.534/ <0.000>
          ----------------------------------------------------------------------------------------------------------------------------------------------------------
          ``````````````````````````````````````````

          This is output about thread creation details in thread mode.    
          User can analyze thread tree and wait time that a parent thread waits its child threads.    

      +  Preemption Info [-p option]    
          ``````````````````````````````````````````
          [Thread Info] [ Elapsed: 2.742 ] [ Start: 75.657 ] [ Running: 139 ] [ CtxSwc: 20255 ] [ LogSize: 5500 KB ] [ Unit: Sec/MB/NR ]
          ==========================================================================================================================================================
          __________Thread Info___________|_____________CPU Info______________|______SCHED Info______|________BLOCK Info________|_____________MEM Info_____________|
                                          |                                   |                      |                          |                                  |
                      Name(  Tid/  Pid)|LF|Usage(    %)|Delay(  Max)|Pri| IRQ |  Yld| Lose|Steal| Mig| Read( MB/  Cnt)|WCnt( MB)| Sum(Usr/Buf/Ker)|Rcl|Wst|DRcl(Nr)|
          ==========================================================================================================================================================
          # CPU: 4

                    CORE/0(-----/-----)|--| 0.19(  6.8)| 0.00( 0.00)|  0| 0.00|    0|    -|    -|   -| 0.00(  0/    0)|   0(  0)|   0(  0/  0/  0)|  0|  0|0.00( 0)|
                    CORE/1(-----/-----)|--| 0.21(  7.5)| 0.00( 0.00)|  0| 0.00|    0|    -|    -|   -| 0.00(  0/    0)|   0(  0)|   0(  0/  0/  0)|  0|  0|0.00( 0)|
                    CORE/2(-----/-----)|--| 0.40( 14.6)| 0.00( 0.00)|  0| 0.00|    0|    -|    -|   -| 0.00(  0/    0)|   0(  0)|   0(  0/  0/  0)|  0|  0|0.00( 0)|
                    CORE/3(-----/-----)|--| 0.17(  6.4)| 0.65( 0.00)|  0| 0.00|    1|    -|    -|   -| 0.00(  0/    0)|   0(  0)|   0(  0/  0/  0)|  0|  0|0.00( 0)|

          ----------------------------------------------------------------------------------------------------------------------------------------------------------
          # Hot: 9

           surface-manager( 1615/ 1615)|  | 0.29( 10.7)| 0.02( 0.00)|  0| 0.00|  161|  314|   77|   4| 0.00(  0/    0)|   0(  0)|   0(  0/  0/  0)|  0|  0|0.00( 0)|
                    guider( 3474/ 3474)|  | 0.06(  2.3)| 0.01( 0.00)|  0| 0.00|    2|   40|    1|   1| 0.00(  0/    0)|   0(  0)|   0(  0/  0/  0)|  0|  0|0.00( 0)|
               tWindowCore( 1442/ 1407)|  | 0.06(  2.3)| 0.01( 0.00)|  0| 0.00|  333|  200|  314|   3| 0.00(  0/    0)|   0(  0)|   0(  0/  0/  0)|  0|  0|0.00( 0)|
             mali-renderer( 1681/ 1615)|  | 0.05(  1.9)| 0.00( 0.00)|  0| 0.00|  559|  101|  540|  10| 0.00(  0/    0)|   0(  0)|   0(  0/  0/  0)|  0|  0|0.00( 0)|
                    guider( 4875/ 4875)|  | 0.05(  1.7)| 0.00( 0.00)|  0| 0.00|    2|   10|    2|   0| 0.00(  0/    0)|   0(  0)|   0(  0/  0/  0)|  0|  0|0.00( 0)|
                  tvideoCC( 2422/ 1613)|  | 0.04(  1.4)| 0.00( 0.00)|  0| 0.00|  285|    7|  268|   2| 0.00(  0/    0)|   0(  0)|   0(  0/  0/  0)|  0|  0|0.00( 0)|
                 pq_thread( 2558/ 1613)|  | 0.04(  1.3)| 0.00( 0.00)|  0| 0.00|  103|   30|   97|   0| 0.00(  0/    0)|   0(  0)|   0(  0/  0/  0)|  0|  0|0.00( 0)|
                  n0000028( 2450/ 1613)|  | 0.03(  1.0)| 0.00( 0.00)|  0| 0.00|  529|    3|  473|   5| 0.00(  0/    0)|   0(  0)|   0(  0/  0/  0)|  0|  0|0.00( 0)|

          ----------------------------------------------------------------------------------------------------------------------------------------------------------
          # PRT: Tid(1615) / Comm(surface-manager) / Total( 0.017) / Threads(45)

             mali-renderer( 1681/    0)|  | 0.01( 40.5)
           com.webos.app.i( 1785/    0)|  | 0.00( 10.9)
                  n0000034( 2512/    0)|  | 0.00(  7.0)
                   tHDMI5V( 2458/    0)|  | 0.00(  6.7)
                  tvideoCC( 2422/    0)|  | 0.00(  4.4)
                  n0000028( 2450/    0)|  | 0.00(  4.1)
                       sdx( 4858/    0)|  | 0.00(  2.8)
                   tAUDATV( 2470/    0)|  | 0.00(  2.7)
                  tCMState( 2490/    0)|  | 0.00(  2.5)
                      tAVD( 2454/    0)|  | 0.00(  2.0)
                  tAUDHDMI( 2469/    0)|  | 0.00(  1.6)
              kworker/u9:1( 1524/    0)|  | 0.00(  1.4)
               rcu_preempt(    7/    0)|  | 0.00(  1.1)
                    sleepd( 2251/    0)|  | 0.00(  0.9)
                  n0000005( 2226/    0)|  | 0.00(  0.9)
                    tHDMI1( 2459/    0)|  | 0.00(  0.8)
           hdmi20_rx_video( 2451/    0)|  | 0.00(  0.8)
                te_monitor(  940/    0)|  | 0.00(  0.8)
            mali-event-hnd( 1676/    0)|  | 0.00(  0.8)
           physical-device( 3010/    0)|  | 0.00(  0.7)
              HSM Read Map( 2548/    0)|  | 0.00(  0.6)
                    tHDMI3( 2461/    0)|  | 0.00(  0.5)
                    tHDMI4( 2462/    0)|  | 0.00(  0.4)
                    tHDMI2( 2460/    0)|  | 0.00(  0.4)
                    ACCT00( 2524/    0)|  | 0.00(  0.4)
             tSettingsDone( 2563/    0)|  | 0.00(  0.4)
                 ARTIMER_T( 2473/    0)|  | 0.00(  0.4)
          ``````````````````````````````````````````

          This is output about preemption details in thread mode.    
          User can analyze which threads had preempted a specific thread.    

      +  Signal Info [-a option]    
          ``````````````````````````````````````````
          [Thread Signal Info]
          ==========================================================================================================================================================
           TYPE        TIME           SENDER(  TID)   SIGNAL           RECEIVER(  TID)
          ==========================================================================================================================================================
           RECV    0.394702                          SIGCHLD               bash(27395)
           SEND    1.892381            rmmod(13336)  SIGCHLD               bash(27395)
           RECV    2.027533                          SIGCHLD               bash(27395)
           SEND    3.525273           insmod(13339)  SIGCHLD               bash(27395)
           RECV    4.047565                          SIGCHLD               bash(27395)
           SEND    5.545286            rmmod(13342)  SIGCHLD               bash(27395)
           RECV    6.547838                          SIGCHLD               bash(27395)
           SEND    7.946579        swapper/4( 0[4])  SIGALRM             screen( 7400)
           RECV    7.946588                          SIGALRM             screen( 7400)
           SEND    8.042445           guider(13349)   SIGINT             guider(13335)
           RECV    8.042476                           SIGINT             guider(13335)
          ----------------------------------------------------------------------------------------------------------------------------------------------------------
          ``````````````````````````````````````````

          This is output about signal traffic in thread mode.    

      +  Dependency Info [-D option]    
          ``````````````````````````````````````````
          [Thread Dependency Info]
          ==========================================================================================================================================================
            Total/Inter                 From( Tid) ->               To( Tid)    Event
          ==========================================================================================================================================================
          # Dep: 182

            0.002/0.000               guider(3474) ->    mali-renderer(1681)    kick
            0.002/0.000        mali-renderer(1681) ->           tHDMI4(2462)    kick
            0.003/0.000               guider(3474) ->              sdx(4858)    kick
            0.003/0.000             n0000028(2450) ->           ACCT00(2524)    kick
            0.004/0.001                                  mali-renderer(1681)    wakeup
            0.012/0.008               guider(3474) ->             qosm(3484)    kick
            0.012/0.001                                    PmLogDaemon(1417)    recv
            0.019/0.007                                  mali-renderer(1681)    wakeup
            0.137/0.118                                  mali-renderer(1681)    wakeup
            0.139/0.002       mali-event-hnd(1676) ->    mali-renderer(1681)    kick
            0.152/0.014      surface-manager(1615) ->    mali-renderer(1681)    kick
            0.154/0.002       mali-event-hnd(1676) ->    mali-renderer(1681)    kick
            0.169/0.015      surface-manager(1615) ->    mali-renderer(1681)    kick
            0.171/0.002       mali-event-hnd(1676) ->    mali-renderer(1681)    kick
            0.185/0.015      surface-manager(1615) ->    mali-renderer(1681)    kick
            0.187/0.002                                  mali-renderer(1681)    wakeup
            0.204/0.017       mali-event-hnd(1676) ->    mali-renderer(1681)    kick
            0.221/0.017       mali-event-hnd(1676) ->            MICOM(2380)    kick
            0.221/0.000       mali-event-hnd(1676) ->    mali-renderer(1681)    kick
            0.269/0.048      surface-manager(1615) ->    mali-renderer(1681)    kick
            0.371/0.102       mali-event-hnd(1676) ->    mali-renderer(1681)    kick
            0.654/0.283                                  mali-renderer(1681)    wakeup
            0.669/0.015      surface-manager(1615) ->    mali-renderer(1681)    kick
            0.804/0.135       mali-event-hnd(1676) ->    mali-renderer(1681)    kick
            1.002/0.198      surface-manager(1615) ->    mali-renderer(1681)    kick
            1.004/0.002       mali-event-hnd(1676) ->    mali-renderer(1681)    kick
            1.018/0.015      surface-manager(1615) ->    mali-renderer(1681)    kick
            1.021/0.002       mali-event-hnd(1676) ->    mali-renderer(1681)    kick
            1.035/0.015      surface-manager(1615) ->    mali-renderer(1681)    kick
            1.037/0.002       mali-event-hnd(1676) ->    mali-renderer(1681)    kick
            1.052/0.015      surface-manager(1615) ->    mali-renderer(1681)    kick
            1.054/0.002       mali-event-hnd(1676) ->    mali-renderer(1681)    kick
            1.068/0.014      surface-manager(1615) ->    mali-renderer(1681)    kick
            1.071/0.002       mali-event-hnd(1676) ->    mali-renderer(1681)    kick
            1.085/0.015      surface-manager(1615) ->    mali-renderer(1681)    kick
            1.087/0.002       mali-event-hnd(1676) ->    mali-renderer(1681)    kick
            1.102/0.015      surface-manager(1615) ->    mali-renderer(1681)    kick
            1.104/0.002       mali-event-hnd(1676) ->    mali-renderer(1681)    kick
            1.118/0.015      surface-manager(1615) ->    mali-renderer(1681)    kick
            1.121/0.002       mali-event-hnd(1676) ->    mali-renderer(1681)    kick
          ``````````````````````````````````````````

          This is output about dependency of each threads in thread mode.    



   2.  Function mode    
       ![guider_func_thread](https://cloud.githubusercontent.com/assets/15862689/20332584/2d58ca8a-abf0-11e6-9112-005dbba2e572.jpg)    
       This is output about thread list profiled in function mode.    
       User can select specific threads (with -g option) and analyze its resource usage by function.    
       But symbol of die threads will not shown.     
       [option] -f    

      +  CPU Info    
          ![guider_func_cpu](https://cloud.githubusercontent.com/assets/15862689/20332586/2d5cd990-abf0-11e6-979c-cd172a9a63bc.jpg)    
          This is output about cpu usage of specific threads by function in function mode.    

      +  Mem Info    
          ![guider_func_mem](https://cloud.githubusercontent.com/assets/15862689/20332585/2d5939b6-abf0-11e6-9c6e-e785f8265667.jpg)    
          This is output about memory usage of specific threads by function in function mode.    
          [option] -e m    

      +  Heap Info    
          ![guider_func_heap](https://cloud.githubusercontent.com/assets/15862689/20266080/c317323a-aab7-11e6-95a8-3b7391cf847d.jpg)
          This is output about heap usage of specific threads by function in function mode.    
          [option] -e h    

      +  Block Info    
          ![guider_func_block](https://cloud.githubusercontent.com/assets/15862689/20256056/7bf12696-aa84-11e6-9ee5-6bed7244f030.jpg)
          This is output about disk(block) usage of specific threads by function in function mode.    
          [option] -e b    


   3.  Top mode    
       ![guider_top](https://cloud.githubusercontent.com/assets/15862689/20267305/5f8b1ef6-aabd-11e6-86e0-ff3b6912404c.jpg)    
       This is output about resource usage of processes profiled in top mode.    
       User can analyze resource usage of process / thread(with -e t) in real-time.    
       [option] top    

       ![guider_filetop](https://cloud.githubusercontent.com/assets/15862689/25810272/947eaeea-344a-11e7-99e0-791bf1ceb81f.jpg)    
       This is output about file usage of system profiled in top mode.    
       User can analyze file usage of system.    
       [option] top -e f    

       ![guider_top_summary](https://cloud.githubusercontent.com/assets/15862689/23285464/b8d929f6-fa74-11e6-9b57-1a45d79a6e6a.jpg)    
       This is output about summarized resource usage of system profiled in top mode.    
       User can analyze summarized resource usage of system.    
       [option] top -o    

       ![guider_top_graph](https://cloud.githubusercontent.com/assets/15862689/23285445/a03e0bf0-fa74-11e6-9f5a-872a3f10fe48.png)    
       ![guider_top_chart](https://cloud.githubusercontent.com/assets/15862689/24597375/67f31f22-1880-11e7-8290-64554ed2859c.png)    
       This is a graph about resource usage of system profiled in top mode.    
       User can analyze resource usage of process / thread(with -e t) by graph.    
       [option] top -I [output file] -e g    


   4.  File mode    
       ![guider_file](https://cloud.githubusercontent.com/assets/15862689/21133009/26590f40-c15a-11e6-97ce-dc9da519a2fb.jpg)    
       This is output about file usage of processes profiled in file mode.    
       User can analyze file usage (on-memory) of process.    
       [option] -F    


   5.  System mode    
       ![guider_system](https://cloud.githubusercontent.com/assets/15862689/20256282/c6f45964-aa85-11e6-9d8c-6911f4a00b49.jpg)    
       This is output about system information in system mode.    
       [option] -y    
   

