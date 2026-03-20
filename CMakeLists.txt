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

    execute_process(COMMAND clear)

    macro(render_pixel x y pixel)
        list(GET newlines ${y} line)
        math(EXPR dx "${x} + 1")
        string(SUBSTRING ${line} 0 ${x} first)
        string(SUBSTRING ${line} ${dx} -1 last)
        set(nextline "${first}${pixel}${last}")
        list(REMOVE_AT newlines ${y})
        list(INSERT newlines ${y} ${nextline})
    endmacro()

    macro(add_food var)
        string(RANDOM LENGTH 2 ALPHABET "0123456789" fx)
        string(RANDOM LENGTH 2 ALPHABET "0123456789" fy)
        if(fx LESS width AND fy LESS height)
            string(REGEX REPLACE "0([0-9])" "\\1" str ${fx}:${fy})
            list(APPEND ${var} ${str})
        endif()
    endmacro(add_food)

    execute_process(COMMAND tput cols
        OUTPUT_VARIABLE width
        OUTPUT_STRIP_TRAILING_WHITESPACE)

    execute_process(COMMAND tput lines
        OUTPUT_VARIABLE height
        OUTPUT_STRIP_TRAILING_WHITESPACE)
    message(${width})
        
    set(w 10)
    set(h 14)
    math(EXPR heightmax "${height} - 1")
    math(EXPR widthmax "${width} - 1")

    foreach(i RANGE ${height})
        string(REPEAT " " ${width} line)
        list(APPEND lines ${line})
    endforeach()

    set(foods "")
    foreach(idx RANGE 10)
        add_food(foods)
    endforeach()

    set(iteration 0)
    set(score 0)
    set(snake "0:10;1:10;2:10;3:10;4:10")
    set(direction "d")

    while(1)

        file(STRINGS cmake_buffer.txt data)
        file(WRITE cmake_buffer.txt "")

        set(newlines ${lines})
        foreach(in ${data})
            if(in STREQUAL "w")
                set(direction ${in})
            elseif(in STREQUAL "a") 
                set(direction ${in})
            elseif(in STREQUAL "s") 
                set(direction ${in})
            elseif(in STREQUAL "d") 
                set(direction ${in})
            endif()
        endforeach()

        # if(direction STREQUAL "w")
        #     math(EXPR h "${h} - 1")
        # elseif(direction STREQUAL "a") 
        #     math(EXPR w "${w} - 1")
        # elseif(direction STREQUAL "s") 
        #     math(EXPR h "${h} + 1")
        # elseif(direction STREQUAL "d") 
        #     math(EXPR w "${w} + 1")
        # endif()

        if(w LESS 0)
            set(w 0)       
        endif()
        if(h LESS 0)
            set(h 0)       
        endif()
        if(w GREATER_EQUAL width)
            set(w ${widthmax})       
        endif()
        if(h GREATER_EQUAL height)
            set(h ${heightmax})       
        endif()

        #list(APPEND snake "${w}:${h}")

        if(${w}:${h} IN_LIST foods)
            math(EXPR score "${score} + 1")
            list(REMOVE_ITEM foods ${w}:${h})
        else()
            #list(POP_FRONT snake)
        endif()

        foreach(food IN LISTS foods)
            string(REPLACE ":" ";" food ${food})
            render_pixel(${food} "x")
        endforeach()
        
        foreach(sn IN LISTS snake)
            string(REPLACE ":" ";" sd ${sn})
            render_pixel(${sd} "█")
        endforeach()

        if(iteration GREATER 10)
            set(iteration 0)
            add_food(foods)
        endif()
        
        math(EXPR iteration "${iteration} + 1")

        execute_process(COMMAND tput cup 0 0)
        message("Score is ${score}")
        foreach(var ${newlines})
            message(${var})
        endforeach()
        
        execute_process(COMMAND sleep 0.15)
    endwhile()

endif()