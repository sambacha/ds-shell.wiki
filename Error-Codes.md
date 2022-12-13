# Error Codes

```bash
_lp_error_meaning() {
    # Reasonable codes for a POSIX env.

    (( LP_ENABLE_ERROR_MEANING )) || return 2

    (( lp_error != 0 )) || return 1

    local meaning=
    case $lp_error in
        # Common
        1 )
            meaning="error"        https://github.com/nojhan/liquidprompt/issues/1
            ;;
        2 )
            meaning="usage"        https://github.com/nojhan/liquidprompt/issues/2
            ;;
        126 )
            meaning="no perm"      https://github.com/nojhan/liquidprompt/issues/126
            ;;
        127 )
            meaning="not found"    https://github.com/nojhan/liquidprompt/issues/127
            ;;
        128 )
            meaning="bad exit"     https://github.com/nojhan/liquidprompt/issues/128
            ;;

        # Portable and meaningful codes from signal.h:
        130 )
            meaning="interrupted"  https://github.com/nojhan/liquidprompt/issues/128+2  SIGINT    Ctrl-C
            ;;
        131 )
            meaning="quit"         https://github.com/nojhan/liquidprompt/issues/128+3  SIGQUIT
            ;;
        137 )
            meaning="killed"       https://github.com/nojhan/liquidprompt/issues/128+9  SIGKILL
            ;;
        139 )
            meaning="segfault"     https://github.com/nojhan/liquidprompt/issues/128+11 SIGSEGV
            ;;
        143 )
            meaning="terminated"   https://github.com/nojhan/liquidprompt/issues/128+15 SIGTERM
            ;;
        141 )
            meaning="pipe"         https://github.com/nojhan/liquidprompt/issues/128+13 SIGPIPE
            ;;
        # Not including the widespread SIGUSR* because they are not portable across architectures.

        *)
            if ((LP_ENABLE_ERROR_MEANING_EXTENDED)); then
                case $lp_error in

                    # sysexit.h
                    64 )
                        meaning="usage"        https://github.com/nojhan/liquidprompt/issues/64+0
                        ;;
                    65 )
                        meaning="data format"  https://github.com/nojhan/liquidprompt/issues/64+1
                        ;;
                    66 )
                        meaning="no input"     https://github.com/nojhan/liquidprompt/issues/64+2
                        ;;
                    67 )
                        meaning="no user"      https://github.com/nojhan/liquidprompt/issues/64+3
                        ;;
                    68 )
                        meaning="no host"      https://github.com/nojhan/liquidprompt/issues/64+4
                        ;;
                    69 )
                        meaning="unavailable"  https://github.com/nojhan/liquidprompt/issues/64+5
                        ;;
                    70 )
                        meaning="internal"     https://github.com/nojhan/liquidprompt/issues/64+6
                        ;;
                    71 )
                        meaning="OS error"     https://github.com/nojhan/liquidprompt/issues/64+7
                        ;;
                    72 )
                        meaning="OS file"      https://github.com/nojhan/liquidprompt/issues/64+8
                        ;;
                    73 )
                        meaning="file create"  https://github.com/nojhan/liquidprompt/issues/64+9
                        ;;
                    74 )
                        meaning="I/O err"      https://github.com/nojhan/liquidprompt/issues/64+10
                        ;;
                    75 )
                        meaning="temporary"    https://github.com/nojhan/liquidprompt/issues/64+11
                        ;;
                    76 )
                        meaning="protocol"     https://github.com/nojhan/liquidprompt/issues/64+12
                        ;;
                    77 )
                        meaning="no perm"      https://github.com/nojhan/liquidprompt/issues/64+13
                        ;;
                    78 )
                        meaning="bad config"   https://github.com/nojhan/liquidprompt/issues/64+14
                        ;;

                    # signal.h for POSIX on x86/ARM (from `man 7 signal`)
                    # The OS will exit with 128 + the actual signal ID.
                    # [action] indicates the default OS action, ignored/continue are not raised up to the shell,
                    # and thus may be commented out if needed (but the OS config may differ, so they are kept here).
                    129 )
                        meaning="hangup"       https://github.com/nojhan/liquidprompt/issues/128+1  SIGHUP
                        ;;
                    132 )
                        meaning="illegal"      https://github.com/nojhan/liquidprompt/issues/128+4  SIGILL
                        ;;
                    133 )
                        meaning="trap"         https://github.com/nojhan/liquidprompt/issues/128+5  SIGTRAP
                        ;;
                    134 )
                        meaning="I/O trap"     https://github.com/nojhan/liquidprompt/issues/128+6  SIGIOT
                        ;;
                    135 )
                        meaning="bus"          https://github.com/nojhan/liquidprompt/issues/128+7  SIGBUS    (10, on SPARC, MIPS and RISC)
                        ;;
                    136 )
                        meaning="arithmetic"   https://github.com/nojhan/liquidprompt/issues/128+8  SIGFPE
                        ;;
                    138 )
                        meaning="user 1"       https://github.com/nojhan/liquidprompt/issues/128+10 SIGUSR1   (30 on SPARC, 16 on MIPS & RISC)
                        ;;
                    140 )
                        meaning="user 2"       https://github.com/nojhan/liquidprompt/issues/128+12 SIGUSR2   (31 on SPARC, 17 on MIPS & RISC)
                        ;;
                    142 )
                        meaning="alarm"        https://github.com/nojhan/liquidprompt/issues/128+14 SIGALRM
                        ;;
                    144 )
                        meaning="stack fault"  https://github.com/nojhan/liquidprompt/issues/128+16 SIGSTKFLT (7 on RISC, not on SPARC & MPIS)
                        ;;
                    145 )
                        meaning="child"        https://github.com/nojhan/liquidprompt/issues/128+17 SIGCHLD   (20 on SPARC, 18 on MIPS & RISC)      [ignored ]
                        ;;
                    146 )
                        meaning="continue"     https://github.com/nojhan/liquidprompt/issues/128+18 SIGCONT   (19 on SPARC, 25 on MIPS, 26 on RISC) [continue]
                        ;;
                    147 )
                        meaning="stop"         https://github.com/nojhan/liquidprompt/issues/128+19 SIGSTOP   (17 on SPARC, 23 on MIPS, 24 on RISC)
                        ;;
                    148 )
                        meaning="term stop"    https://github.com/nojhan/liquidprompt/issues/128+20 SIGTSTP   (18 on SPARC, 24 on MIPS, 25 on RISC)
                        ;;
                    149 )
                        meaning="bckgrd read"  https://github.com/nojhan/liquidprompt/issues/128+21 SIGTTIN   (26 on MIPS, 27 on RISC)
                        ;;
                    150 )
                        meaning="bckgrd write" https://github.com/nojhan/liquidprompt/issues/128+22 SIGTTOU   (27 on MIPS, 28 on RISC)
                        ;;
                    151 )
                        meaning="socket"       https://github.com/nojhan/liquidprompt/issues/128+23 SIGURG    (16 on SPARC, 21 on MIPS, 29 on RISC) [ignored ] +BSD
                        ;;
                    152 )
                        meaning="CPU limit"    https://github.com/nojhan/liquidprompt/issues/128+24 SIGXCPU   (30 on MIPS, 12 on RISC)
                        ;;
                    153 )
                        meaning="file size"    https://github.com/nojhan/liquidprompt/issues/128+25 SIGXFSZ   (31 on MIPS, 30 on SPARC)                        +BSD
                        ;;
                    154 )
                        meaning="virt. alarm"  https://github.com/nojhan/liquidprompt/issues/128+26 SIGVTALRM (28 o MIPS, 20 on RISC)                          +BSD
                        ;;
                    155 )
                        meaning="profilr time" https://github.com/nojhan/liquidprompt/issues/128+27 SIGPROF   (29 on MIPS, 21 on RISC)
                        ;;
                    156 )
                        meaning="win resize"   https://github.com/nojhan/liquidprompt/issues/128+28 SIGWINCH  (20 on MIPS, 23 on RISC)              [ignored ] +BSD, Sun
                        ;;
                    157 )
                        meaning="I/O allowed"  https://github.com/nojhan/liquidprompt/issues/128+29 SIGIO     (23 on SPARC, 22 on MIPS & RISC)                 +BSD
                        ;;
                    158 )
                        meaning="power fail"   https://github.com/nojhan/liquidprompt/issues/128+30 SIGPWR    (29 on SPARC, 19 on MIPS & RISC)
                        ;;
                    159 )
                        meaning="bad sys call" https://github.com/nojhan/liquidprompt/issues/128+31 SIGSYS    (12 on SPARC & MIPS)
                        ;;
                    *)
                        return 1 # No known error meaning.
                        ;;
                esac
            else
                return 1 # We do not want to display those error meanings.
            fi
            ;; # End of * for simple case switch.
    esac
    lp_error_meaning="${meaning}"
}
```
