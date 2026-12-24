# apue.3e 的 CMake 接入层：只描述“原书自带的 libapue 库”和“原书自带的可执行示例”。
# 本项目自己手抄的代码在仓库根目录的 src/ 中，不在这里。
#
# 三个常用组合：
#   cmake -S . -B build                                   # 默认：库 + 原书示例
#   cmake -S . -B build -DAPUE_3E_BUILD_EXAMPLES=OFF      # 只构建 libapue.a（以及 src/ 的手抄代码）
#   cmake -S . -B build -DAPUE_3E_BUILD_LIBRARY=OFF       # 不产出 libapue.a，只构建可执行程序
#
# 注意：示例要调用 libapue 里的函数，所以“只构建示例”时仍要编译库的源文件。
# 这种情况下用内部静态库保存这些目标文件，但不产出公开的 libapue.a；
# 内部库放在构建目录的 CMakeFiles 下，名字和路径都表明它不是交付的库产品。

include(CMakeDependentOption)

option(APUE_3E_BUILD_LIBRARY "将 apue.3e/lib 构建为 libapue.a" ON)
option(APUE_3E_BUILD_EXAMPLES "构建 apue.3e 原书中带 main 的程序（目标名都带 apue_3e_ 前缀）" ON)

if(NOT APUE_3E_BUILD_LIBRARY AND NOT APUE_3E_BUILD_EXAMPLES)
    message(FATAL_ERROR
        "APUE_3E_BUILD_LIBRARY 和 APUE_3E_BUILD_EXAMPLES 不能同时为 OFF。"
        "至少选择一项，或不要把这个子目录加入构建。")
endif()

find_package(Threads REQUIRED)

set(_apue_3e_dir "${CMAKE_CURRENT_SOURCE_DIR}")

# 对应 apue.3e/lib/Makefile 中的 OBJS。不要用 GLOB 收 lib/*.c：
# 那里还有 Solaris/BSD 专用实现或备用实现，它们不是 Linux 版 libapue.a 的成员。
set(_apue_3e_library_sources
    lib/bufargs.c
    lib/cliconn.c
    lib/clrfl.c
    lib/daemonize.c
    lib/error.c
    lib/errorlog.c
    lib/lockreg.c
    lib/locktest.c
    lib/openmax.c
    lib/pathalloc.c
    lib/popen.c
    lib/prexit.c
    lib/prmask.c
    lib/ptyfork.c
    lib/ptyopen.c
    lib/readn.c
    lib/recvfd.c
    lib/senderr.c
    lib/sendfd.c
    lib/servaccept.c
    lib/servlisten.c
    lib/setfd.c
    lib/setfl.c
    lib/signal.c
    lib/signalintr.c
    lib/sleepus.c
    lib/spipe.c
    lib/tellwait.c
    lib/ttymodes.c
    lib/writen.c
)

# 两种情况都用静态库（ARCHIVE），让链接器按需抽取成员。不要简单改成 OBJECT：
# errorlog.c 约定由调用者定义 log_to_stderr，并非所有示例都定义；OBJECT 库会把
# 这个未引用的成员也交给链接器，导致无关示例出现未定义符号。静态库只抽取真正
# 被引用的成员，正好解决这个问题；区别只是公开还是内部产物。
add_library(apue_3e_library STATIC ${_apue_3e_library_sources})
set(_apue_3e_link_target apue_3e_library)

add_library(APUE::apue ALIAS ${_apue_3e_link_target})
if(APUE_3E_BUILD_LIBRARY)
    set_target_properties(${_apue_3e_link_target} PROPERTIES OUTPUT_NAME apue)
else()
    # 仅示例模式：给示例用的内部实现细节，不是给别人链接的 libapue.a。
    set_target_properties(${_apue_3e_link_target} PROPERTIES
        OUTPUT_NAME apue_3e_internal
        ARCHIVE_OUTPUT_DIRECTORY "${CMAKE_CURRENT_BINARY_DIR}/CMakeFiles/apue_3e_internal")
endif()

target_include_directories(${_apue_3e_link_target} PUBLIC "${_apue_3e_dir}/include")
target_compile_definitions(${_apue_3e_link_target} PUBLIC LINUX _GNU_SOURCE)
target_link_libraries(${_apue_3e_link_target} PUBLIC
    Threads::Threads
    ${CMAKE_DL_LIBS}
    rt
)

if(APUE_3E_BUILD_EXAMPLES)
    # 原书示例程序的输出名也全部用 apue_3e_ 前缀，和 src/ 下自己手抄的目标一眼可分。
    function(apue_3e_add_example target)
        add_executable("${target}" ${ARGN})
        target_link_libraries("${target}" PRIVATE ${_apue_3e_link_target})
    endfunction()

    set(_apue_3e_example_targets "")
    file(GLOB_RECURSE _apue_3e_sources CONFIGURE_DEPENDS "${_apue_3e_dir}/*.c")

    foreach(source IN LISTS _apue_3e_sources)
        file(RELATIVE_PATH relative "${_apue_3e_dir}" "${source}")

        # 库自己的 .c 文件不是示例程序。
        if(relative MATCHES "^lib/")
            continue()
        endif()

        # 四个 ipc2 子目录是“多个 .c 链接成同一个程序”的小工程，单独处理。
        # 其中 opend 的 main.c 配 poll 或 select 两套事件循环，各生成一个程序。
        if(relative STREQUAL "ipc2/open/main.c"
                OR relative STREQUAL "ipc2/open.fe/main.c"
                OR relative STREQUAL "ipc2/opend/main.c"
                OR relative STREQUAL "ipc2/opend.fe/main.c")
            continue()
        endif()

        # environ/cmd2.c 是书中用来讲解 setjmp/longjmp 的节选：函数体里直接印着
        # “. . .”，既不是合法 C，也没有在原书 Makefile 中作为程序构建。
        # 它是示例片段，不是可执行示例；不要为了凑出目标而擅自补全书里的代码。
        if(relative STREQUAL "environ/cmd2.c")
            continue()
        endif()

        file(READ "${source}" source_contents)
        if(NOT source_contents MATCHES "main[ \t\r\n]*\\(")
            continue()
        endif()

        get_filename_component(stem "${source}" NAME_WE)
        get_filename_component(directory "${relative}" DIRECTORY)
        string(TOLOWER "${directory}_${stem}" slug)
        string(REGEX REPLACE "[^a-z0-9_]+" "_" slug "${slug}")
        set(target "apue_3e_${slug}")

        if(TARGET "${target}")
            message(FATAL_ERROR "apue.3e 示例目标重名：${target}（${relative}）")
        endif()

        # 原书有些程序由多个 .c 组成：主文件有 main，配套文件只有辅助函数。
        # 通用 GLOB 只会给带 main 的文件建目标，所以这里照原 Makefile 的链接规则
        # 补上辅助源文件。不要把这些辅助源文件都塞进 libapue.a：
        # 它们大多是某一章专用，甚至与库里的备用实现重名，不属于 libapue 的成员。
        set(_apue_3e_extra_sources "")
        if(relative STREQUAL "daemons/reread.c" OR relative STREQUAL "daemons/reread2.c")
            # already_running() 的实现在 single.c，其中调用的 lockfile() 则来自
            # advio/lockfile.c；两者都不在 libapue.a 中。
            list(APPEND _apue_3e_extra_sources "daemons/single.c" "advio/lockfile.c")
        elseif(relative STREQUAL "db/t4.c")
            # 原书 db 目录自己构成一个小型数据库库；这里直接与测试程序一起编译，
            # 不为它额外增加公开的库目标。db.c 不属于 libapue.a。
            list(APPEND _apue_3e_extra_sources "db/db.c")
        elseif(relative STREQUAL "printer/print.c")
            # getaddrlist/tread 等来自 printer/util.c，connect_retry 来自 clconn2.c。
            list(APPEND _apue_3e_extra_sources "printer/util.c" "sockets/clconn2.c")
        elseif(relative STREQUAL "printer/printd.c")
            # 打印守护进程还需要 initserver()，它来自 initsrv2.c。
            list(APPEND _apue_3e_extra_sources
                "printer/util.c" "sockets/clconn2.c" "sockets/initsrv2.c")
        elseif(relative STREQUAL "pty/main.c")
            # pty 驱动示例由 main.c、loop.c、driver.c 三块组成。
            list(APPEND _apue_3e_extra_sources "pty/loop.c" "pty/driver.c")
        elseif(relative STREQUAL "signals/tsleep2.c")
            # sleep2() 是可被信号打断的 sleep 实现；它不是 libapue 的成员。
            list(APPEND _apue_3e_extra_sources "signals/sleep2.c")
        elseif(relative STREQUAL "sockets/ruptime.c")
            list(APPEND _apue_3e_extra_sources "sockets/clconn2.c")
        elseif(relative STREQUAL "sockets/ruptimed.c"
                OR relative STREQUAL "sockets/ruptimed-fd.c"
                OR relative STREQUAL "sockets/ruptimed-dg.c")
            list(APPEND _apue_3e_extra_sources "sockets/initsrv2.c")
        elseif(relative STREQUAL "threadctl/timeout.c")
            # timeout.c 有 main，但调用 detach.c 中的 makethread()；原 Makefile
            # 在 Linux 上只把 timeout.o 当教学对象编译，没有链接成完整程序。
            list(APPEND _apue_3e_extra_sources "threadctl/detach.c")
        endif()

        apue_3e_add_example("${target}" "${source}" ${_apue_3e_extra_sources})
        list(APPEND _apue_3e_example_targets "${target}")
    endforeach()

    # 这些目标名保留了原程序的用途；二进制同样以 apue_3e_ 开头，且全部输出到 build/bin。
    apue_3e_add_example(apue_3e_ipc2_open_openclient
        ipc2/open/main.c ipc2/open/open.c)
    apue_3e_add_example(apue_3e_ipc2_open_fe_openclient
        ipc2/open.fe/main.c ipc2/open.fe/open.c)
    apue_3e_add_example(apue_3e_ipc2_opend_fe_opend
        ipc2/opend.fe/main.c ipc2/opend.fe/cliargs.c ipc2/opend.fe/request.c)
    apue_3e_add_example(apue_3e_ipc2_opend_poll
        ipc2/opend/main.c ipc2/opend/cliargs.c ipc2/opend/client.c ipc2/opend/request.c ipc2/opend/loop.poll.c)
    apue_3e_add_example(apue_3e_ipc2_opend_select
        ipc2/opend/main.c ipc2/opend/cliargs.c ipc2/opend/client.c ipc2/opend/request.c ipc2/opend/loop.select.c)

    list(APPEND _apue_3e_example_targets
        apue_3e_ipc2_open_openclient
        apue_3e_ipc2_open_fe_openclient
        apue_3e_ipc2_opend_fe_opend
        apue_3e_ipc2_opend_poll
        apue_3e_ipc2_opend_select
    )

    # 一个方便的聚合入口：cmake --build build --target apue_3e_examples
    add_custom_target(apue_3e_examples DEPENDS ${_apue_3e_example_targets})
endif()
