cmake_minimum_required(VERSION 3.22)

project(Game)

if(NOT CONFIGURE_DONE)
    execute_process(COMMAND mkfifo cmake_input ERROR_QUIET OUTPUT_QUIET)

    file(WRITE launcher.sh "!/bin/sh
mkfifo cmake_input
tee cmake_buffer.txt < cmake_input > /dev/null &
cmake . -B game -DCONFIGURE_DONE=ON &

exec 3>cmake_input

# disable echo
stty -echo
tput civis

cleanup() {
    tput cnorm
    stty echo
}

trap cleanup EXIT  # always restore echo on exit

while true; do
    if read -t 0.1 -n 1 line; then
        printf \"%s\\n\" \"$line\" >&3
    fi
done")

    execute_process(COMMAND bash -c "bash ./launcher.sh < /dev/tty > /dev/tty 2>&1")
else()
    string(ASCII 27 Esc)
    set(ColourReset "${Esc}[m")
    set(ColourBold  "${Esc}[1m")
    set(Red         "${Esc}[31m")
    set(Green       "${Esc}[32m")
    set(Yellow      "${Esc}[33m")
    set(Blue        "${Esc}[34m")
    set(Magenta     "${Esc}[35m")
    set(Cyan        "${Esc}[36m")
    set(White       "${Esc}[37m")
    set(BoldRed     "${Esc}[1;31m")
    set(BoldGreen   "${Esc}[1;32m")
    set(BoldYellow  "${Esc}[1;33m")
    set(BoldBlue    "${Esc}[1;34m")
    set(BoldMagenta "${Esc}[1;35m")
    set(BoldCyan    "${Esc}[1;36m")
    set(BoldWhite   "${Esc}[1;37m")
    execute_process(COMMAND clear)

    macro(render_pixel x y pixel)
        get_index(idx ${x} ${y})
        # list(GET newlines ${idx} line)
        # math(EXPR dx "${x} + 1")
        # string(SUBSTRING ${line} 0 ${x} first)
        # string(SUBSTRING ${line} ${dx} -1 last)
        # set(nextline "${first}${pixel}${last}")
        list(REMOVE_AT newlines ${idx})
        list(INSERT newlines ${idx} ${pixel})
    endmacro()

    macro(add_food var)
        string(RANDOM LENGTH 2 ALPHABET "0123456789" fx)
        string(RANDOM LENGTH 2 ALPHABET "0123456789" fy)
        if(fx LESS width AND fy LESS height)
            string(REGEX REPLACE "0([0-9])" "\\1" str ${fx}:${fy})
            list(APPEND ${var} ${str})
        endif()
    endmacro(add_food)
    
    macro(get_index var x y)
        math(EXPR ${var} "${y} * (${width} + 1) + ${x}")
    endmacro()
    
    execute_process(COMMAND tput cols
        OUTPUT_VARIABLE width
        OUTPUT_STRIP_TRAILING_WHITESPACE)

    execute_process(COMMAND tput lines
        OUTPUT_VARIABLE height
        OUTPUT_STRIP_TRAILING_WHITESPACE)
    message(${width})
        
    set(w 4)
    set(h 10)
    math(EXPR heightmax "${height} - 1")
    math(EXPR widthmax "${width} - 1")
    math(EXPR idxmax "${width} * ${height}")

    foreach(i RANGE ${height})
        string(REPEAT ".;" ${width} line)
        list(APPEND lines ${line}\n)
    endforeach()

    set(iteration 0)
    set(score 0)
    set(snake "0:10;1:10;2:10;3:10;4:10")
    set(direction "d")

    # test size
    set(WIDTH 60)
    set(HEIGHT 30)

    set(SCALE 16)

    set(vertex0_X 10)
    set(vertex0_Y 5)
    set(vertex1_X 50)
    set(vertex1_Y 8)
    set(vertex2_X 30)
    set(vertex2_Y 25)

    macro(edge ax ay bx by px py out)
        math(EXPR ${out} "(${px} - ${ax}) * (${by} - ${ay}) - (${py} - ${ay}) * (${bx} - ${ax})")
    endmacro()

    function(draw_triangle V0_X V0_Y V1_X V1_Y V2_X V2_Y)
        math(EXPR V0_X "${V0_X} * ${SCALE}")
        math(EXPR V0_Y "${V0_Y} * ${SCALE}")
        math(EXPR V1_X "${V1_X} * ${SCALE}")
        math(EXPR V1_Y "${V1_Y} * ${SCALE}")
        math(EXPR V2_X "${V2_X} * ${SCALE}")
        math(EXPR V2_Y "${V2_Y} * ${SCALE}")

        math(EXPR E0_dx "${SCALE} * (${V2_Y} - ${V1_Y})")
        math(EXPR E0_dy "${SCALE} * (-${V2_X} + ${V1_X})")

        math(EXPR E1_dx "${SCALE} * (${V0_Y} - ${V2_Y})")
        math(EXPR E1_dy "${SCALE} * (-${V0_X} + ${V2_X})")

        math(EXPR E2_dx "${SCALE} * (${V1_Y} - ${V0_Y})")
        math(EXPR E2_dy "${SCALE} * (-${V1_X} + ${V0_X})")

        math(EXPR py0 "${SCALE} / 2")
        math(EXPR px0 "${SCALE} / 2")

        edge(${V1_X} ${V1_Y} ${V2_X} ${V2_Y} ${px0} ${py0} w0_row)
        edge(${V2_X} ${V2_Y} ${V0_X} ${V0_Y} ${px0} ${py0} w1_row)
        edge(${V0_X} ${V0_Y} ${V1_X} ${V1_Y} ${px0} ${py0} w2_row)

        foreach(y RANGE ${HEIGHT})
        if(y EQUAL ${HEIGHT})
            break()
        endif()

        set(w0 ${w0_row})
        set(w1 ${w1_row})
        set(w2 ${w2_row})

        foreach(x RANGE ${WIDTH})
            if(x EQUAL ${WIDTH})
                break()
            endif()

            if(w0 GREATER_EQUAL 0 AND w1 GREATER_EQUAL 0 AND w2 GREATER_EQUAL 0)
                render_pixel(${x} ${y} "#")
            endif()

            math(EXPR w0 "${w0} + ${E0_dx}")
            math(EXPR w1 "${w1} + ${E1_dx}")
            math(EXPR w2 "${w2} + ${E2_dx}")
        endforeach()

        math(EXPR w0_row "${w0_row} + ${E0_dy}")
        math(EXPR w1_row "${w1_row} + ${E1_dy}")
        math(EXPR w2_row "${w2_row} + ${E2_dy}")
        endforeach()
    endfunction()

    while(1)

        file(STRINGS cmake_buffer.txt data)
        file(WRITE cmake_buffer.txt "")

        set(newlines ${lines})
        foreach(in ${data})
            if(in STREQUAL "w")
                math(EXPR vertex2_Y "${vertex2_Y} - 1")
            elseif(in STREQUAL "a") 
                math(EXPR vertex2_X "${vertex2_X} - 1")
            elseif(in STREQUAL "s") 
                math(EXPR vertex2_Y "${vertex2_Y} + 1")
            elseif(in STREQUAL "d") 
                math(EXPR vertex2_X "${vertex2_X} + 1")
            endif()
        endforeach()

        if(vertex2_X LESS 0)
            set(vertex2_X 0)       
        endif()
        if(vertex2_Y LESS 0)
            set(vertex2_Y 0)       
        endif()
        if(vertex2_X GREATER_EQUAL width)
            set(vertex2_X ${widthmax})       
        endif()
        if(vertex2_Y GREATER_EQUAL height)
            set(vertex2_Y ${heightmax})       
        endif()
        
        draw_triangle(
            ${vertex0_X}
            ${vertex0_Y}
            ${vertex1_X}
            ${vertex1_Y}
            ${vertex2_X}
            ${vertex2_Y}
        )

        execute_process(COMMAND tput cup 0 0)
        message(${newlines})
        execute_process(COMMAND sleep 0.15)
    endwhile()

endif()