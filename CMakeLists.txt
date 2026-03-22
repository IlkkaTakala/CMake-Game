cmake_minimum_required(VERSION 3.22)

project(Game)
option(DEPTH_BUFFERING ON)

if(NOT CONFIGURE_DONE)
    execute_process(COMMAND mkfifo cmake_input ERROR_QUIET OUTPUT_QUIET)

    if(NOT OBJ)
        set(OBJ sphere)
    endif()
    
    file(WRITE sphere.obj "# Blender 5.0.1
# www.blender.org
o Icosphere
v 0.174977 -159.893356 -0.043521
v 115.950974 -71.447746 84.071678
v -44.046623 -71.447746 136.058884
v -142.933014 -71.447746 -0.043521
v -44.046623 -71.447746 -136.145920
v 115.950974 -71.447746 -84.158722
v 44.396580 71.661057 136.058884
v -115.601021 71.661057 84.071678
v -117.934052 70.239021 -83.578430
v 44.396580 71.661057 -136.145920
v 143.282974 71.661057 -0.043521
v 0.174977 160.106644 -0.043521
s 0
f 1 2 3
f 2 1 6
f 1 3 4
f 1 4 5
f 1 5 6
f 2 6 11
f 3 2 7
f 4 3 8
f 5 4 9
f 6 5 10
f 2 11 7
f 3 7 8
f 4 8 9
f 5 9 10
f 6 10 11
f 7 11 12
f 8 7 12
f 9 8 12
f 10 9 12
f 11 10 12
    ")

    file(WRITE launcher.sh "!/bin/sh
mkfifo cmake_input
tee cmake_buffer.txt < cmake_input > /dev/null &
cmake . -B game -DCONFIGURE_DONE=ON -DOBJ=${OBJ} &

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

    set(costable 10000 9998 9993 9986 9975 9961 9945 9925 9902 9876 9848 9816 9781 9743 9702 9659 9612 9563 9510 9455 9396 9335 9271 9205 9135 9063 8987 8910 8829 8746 8660 8571 8480 8386 8290 8191 8090 7986 7880 7771 7660 7547 7431 7313 7193 7071 6946 6819 6691 6560 6427 6293 6156 6018 5877 5735 5591 5446 5299 5150 5000 4848 4694 4539 4383 4226 4067 3907 3746 3583 3420 3255 3090 2923 2756 2588 2419 2249 2079 1908 1736 1564 1391 1218 1045 871 697 523 348 174 0 -174 -348 -523 -697 -871 -1045 -1218 -1391 -1564 -1736 -1908 -2079 -2249 -2419 -2588 -2756 -2923 -3090 -3255 -3420 -3583 -3746 -3907 -4067 -4226 -4383 -4539 -4694 -4848 -5000 -5150 -5299 -5446 -5591 -5735 -5877 -6018 -6156 -6293 -6427 -6560 -6691 -6819 -6946 -7071 -7193 -7313 -7431 -7547 -7660 -7771 -7880 -7986 -8090 -8191 -8290 -8386 -8480 -8571 -8660 -8746 -8829 -8910 -8987 -9063 -9135 -9205 -9271 -9335 -9396 -9455 -9510 -9563 -9612 -9659 -9702 -9743 -9781 -9816 -9848 -9876 -9902 -9925 -9945 -9961 -9975 -9986 -9993 -9998 -10000)
    set(sintable 0 174 348 523 697 871 1045 1218 1391 1564 1736 1908 2079 2249 2419 2588 2756 2923 3090 3255 3420 3583 3746 3907 4067 4226 4383 4539 4694 4848 5000 5150 5299 5446 5591 5735 5877 6018 6156 6293 6427 6560 6691 6819 6946 7071 7193 7313 7431 7547 7660 7771 7880 7986 8090 8191 8290 8386 8480 8571 8660 8746 8829 8910 8987 9063 9135 9205 9271 9335 9396 9455 9510 9563 9612 9659 9702 9743 9781 9816 9848 9876 9902 9925 9945 9961 9975 9986 9993 9998 10000 9998 9993 9986 9975 9961 9945 9925 9902 9876 9848 9816 9781 9743 9702 9659 9612 9563 9510 9455 9396 9335 9271 9205 9135 9063 8987 8910 8829 8746 8660 8571 8480 8386 8290 8191 8090 7986 7880 7771 7660 7547 7431 7313 7193 7071 6946 6819 6691 6560 6427 6293 6156 6018 5877 5735 5591 5446 5299 5150 5000 4848 4694 4539 4383 4226 4067 3907 3746 3583 3420 3255 3090 2923 2756 2588 2419 2249 2079 1908 1736 1564 1391 1218 1045 871 697 523 348 174 0)

    macro(get_cos value rot)
        if(${rot} GREATER 180)
            math(EXPR temprot "360 - ${rot}")
            list(GET costable ${temprot} ${value})
        else()
            list(GET costable ${rot} ${value})
        endif()
    endmacro()

    macro(get_sin value rot)
        if(${rot} GREATER 180)
            math(EXPR temprot "360 - ${rot}")
            list(GET sintable ${temprot} ${value})
            set(${value} -${${value}})
        else()
            list(GET sintable ${rot} ${value})
        endif()
    endmacro()

    string(ASCII 27 Esc)
    set(ColourReset "${Esc}|-m")
    set(ColourBold  "${Esc}|-1m")
    set(Red         "${Esc}|-31m")
    set(Green       "${Esc}|-32m")
    set(Yellow      "${Esc}|-33m")
    set(Blue        "${Esc}|-34m")
    set(Magenta     "${Esc}|-35m")
    set(Cyan        "${Esc}|-36m")
    set(White       "${Esc}|-37m")
    
    execute_process(COMMAND clear)

    if(DEPTH_BUFFERING)
    macro(render_pixel x y z pixel)
        get_index(idx ${x} ${y})
        list(GET depthbuffer ${idx} depth)
        if(${z} LESS_EQUAL depth)
            list(REMOVE_AT framebuffer ${idx})
            list(INSERT framebuffer ${idx} ${pixel})
            list(REMOVE_AT depthbuffer ${idx})
            list(INSERT depthbuffer ${idx} ${z})
        endif()
    endmacro()
    else()
    macro(render_pixel x y z pixel)
        get_index(idx ${x} ${y})
        list(REMOVE_AT framebuffer ${idx})
        list(INSERT framebuffer ${idx} ${pixel})
    endmacro()
    endif()

    macro(get_random_coordinate var)
        string(RANDOM LENGTH 2 ALPHABET "0123456789" fx)
        string(RANDOM LENGTH 2 ALPHABET "0123456789" fy)
        if(fx LESS width AND fy LESS height)
            string(REGEX REPLACE "0([0-9])" "\\1" str ${fx}:${fy})
            set(${var} ${str})
        endif()
    endmacro(get_random_coordinate)
    
    macro(get_index var x y)
        math(EXPR ${var} "${y} * (${width} + 1) + ${x}")
    endmacro()
    
    execute_process(COMMAND tput cols
        OUTPUT_VARIABLE width
        OUTPUT_STRIP_TRAILING_WHITESPACE)

    execute_process(COMMAND tput lines
        OUTPUT_VARIABLE height
        OUTPUT_STRIP_TRAILING_WHITESPACE)
        
    foreach(i RANGE ${height})
        string(REPEAT " ;" ${width} line)
        string(REPEAT "9999999;" ${width} depth)
        list(APPEND defaultbuffer ${line}\n)
        list(APPEND defaultdepth ${depth}\n)
    endforeach()

    set(CAM_X 200)
    set(CAM_Y 0)
    set(CAM_Z -400)

    function(load_obj name outX outY outZ)
        file(STRINGS ${name} data)
        if(NOT data)
            return()
        endif()
        set(vertsX 0)
        set(vertsY 0)
        set(vertsZ 0)
        foreach(line IN LISTS data)
            if(line MATCHES "^v ")
                string(REGEX MATCHALL " -?[0-9]*" line ${line})
                list(GET line 0 vX)
                list(GET line 1 vY)
                list(GET line 2 vZ)
                list(APPEND vertsX ${vX}) 
                list(APPEND vertsY ${vY}) 
                list(APPEND vertsZ ${vZ}) 
            elseif(line MATCHES "^f ")
                string(REGEX MATCHALL " [0-9]*" line ${line})
                string(REPLACE ";" "" line ${line})
                list(APPEND faces ${line}) 
            endif()
        endforeach()

        foreach(face IN LISTS faces)
            string(REPLACE " " ";" face ${face})
            list(GET vertsX ${face} vX)
            list(GET vertsY ${face} vY)
            list(GET vertsZ ${face} vZ)
            list(APPEND finalX ${vX})
            list(APPEND finalY ${vY})
            list(APPEND finalZ ${vZ})
        endforeach()

        list(TRANSFORM finalX STRIP)
        list(TRANSFORM finalY STRIP)
        list(TRANSFORM finalZ STRIP)

        set(${outX} ${finalX} PARENT_SCOPE) 
        set(${outY} ${finalY} PARENT_SCOPE) 
        set(${outZ} ${finalZ} PARENT_SCOPE)
    endfunction()

    macro(edge ax ay bx by px py out)
        math(EXPR ${out} "(${px} - ${ax}) * (${by} - ${ay}) - (${py} - ${ay}) * (${bx} - ${ax})")
    endmacro()

    set(FOCAL 512)
    macro(draw_triangle inV0_X inV0_Y inV0_Z inV1_X inV1_Y inV1_Z inV2_X inV2_Y inV2_Z pixel)
        if(${inV0_Z} GREATER 0 AND ${inV1_Z} GREATER 0 AND ${inV2_Z} GREATER 0)
        math(EXPR V0_X "(${inV0_X} * ${FOCAL}) / ${inV0_Z} + (${width} * 8)")
        math(EXPR V0_Y "(${inV0_Y} * ${FOCAL}) / ${inV0_Z} + (${height} * 8)")
        math(EXPR V1_X "(${inV1_X} * ${FOCAL}) / ${inV1_Z} + (${width} * 8)")
        math(EXPR V1_Y "(${inV1_Y} * ${FOCAL}) / ${inV1_Z} + (${height} * 8)")
        math(EXPR V2_X "(${inV2_X} * ${FOCAL}) / ${inV2_Z} + (${width} * 8)")
        math(EXPR V2_Y "(${inV2_Y} * ${FOCAL}) / ${inV2_Z} + (${height} * 8)")

        math(EXPR E0_dx "16 * (${V2_Y} - ${V1_Y})")
        math(EXPR E0_dy "16 * (-${V2_X} + ${V1_X})")

        math(EXPR E1_dx "16 * (${V0_Y} - ${V2_Y})")
        math(EXPR E1_dy "16 * (-${V0_X} + ${V2_X})")

        math(EXPR E2_dx "16 * (${V1_Y} - ${V0_Y})")
        math(EXPR E2_dy "16 * (-${V1_X} + ${V0_X})")

        set(py0 8)
        set(px0 8)

        set(sortX ${V0_X} ${V1_X} ${V2_X})
        set(sortY ${V0_Y} ${V1_Y} ${V2_Y})
        list(SORT sortX COMPARE NATURAL)
        list(SORT sortY COMPARE NATURAL)
        list(GET sortX 0 minX)
        list(GET sortY 0 minY)
        math(EXPR minX "${minX} / 16")
        math(EXPR minY "${minY} / 16")
        if(minX LESS 0)
            set(minX 0)
        endif()
        if(minY LESS 0)
            set(minY 0)
        endif()

        list(GET sortX -1 maxX)
        list(GET sortY -1 maxY)
        math(EXPR maxX "${maxX} / 16")
        math(EXPR maxY "${maxY} / 16")
        if(maxX GREATER_EQUAL ${width})
            math(EXPR maxX "${width} - 1")
        endif()
        if(maxY GREATER_EQUAL ${height})
            math(EXPR maxY "${height} - 1")
        endif()

        math(EXPR depth "(${inV0_Z} + ${inV1_Z} + ${inV2_Z}) / 3")

        if(minX LESS maxX AND minY LESS maxY)
            edge(${V1_X} ${V1_Y} ${V2_X} ${V2_Y} ${px0} ${py0} w0_row)
            edge(${V2_X} ${V2_Y} ${V0_X} ${V0_Y} ${px0} ${py0} w1_row)
            edge(${V0_X} ${V0_Y} ${V1_X} ${V1_Y} ${px0} ${py0} w2_row)

            math(EXPR w0_row "${w0_row} + ${E0_dy} * ${minY}")
            math(EXPR w1_row "${w1_row} + ${E1_dy} * ${minY}")
            math(EXPR w2_row "${w2_row} + ${E2_dy} * ${minY}")
            foreach(y RANGE ${minY} ${maxY})

            math(EXPR w0 "${w0_row} + ${E0_dx} * ${minX}")
            math(EXPR w1 "${w1_row} + ${E1_dx} * ${minX}")
            math(EXPR w2 "${w2_row} + ${E2_dx} * ${minX}")

            foreach(x RANGE ${minX} ${maxX})

                if(w0 GREATER_EQUAL 0 AND w1 GREATER_EQUAL 0 AND w2 GREATER_EQUAL 0)
                    render_pixel(${x} ${y} ${depth} ${pixel})
                endif()

                math(EXPR w0 "${w0} + ${E0_dx}")
                math(EXPR w1 "${w1} + ${E1_dx}")
                math(EXPR w2 "${w2} + ${E2_dx}")
            endforeach()

            math(EXPR w0_row "${w0_row} + ${E0_dy}")
            math(EXPR w1_row "${w1_row} + ${E1_dy}")
            math(EXPR w2_row "${w2_row} + ${E2_dy}")
            endforeach()
        endif()
        endif()
    endmacro()

    macro(draw_mesh inX inY inZ pixel rotation)
        set(verts "")
        get_cos(cos ${rotation})
        get_sin(sin ${rotation})
        foreach(v IN ZIP_LISTS ${inX} ${inY} ${inZ})
            math(EXPR V0_X "(${v_0} * ${cos} / 10000 + ${v_2} * ${sin} / 10000) - ${CAM_X}")
            math(EXPR V0_Y "${v_1} - ${CAM_Y}")
            math(EXPR V0_Z "(${v_2} * ${cos} / 10000 - ${v_0} * ${sin} / 10000) - ${CAM_Z}")
            list(APPEND verts ${V0_X} ${V0_Y} ${V0_Z})
        endforeach()

        list(LENGTH verts numverts)
        math(EXPR numverts "${numverts} - 1")

        if(numverts GREATER 0)
            set(c 1)
            foreach(face RANGE 0 ${numverts} 9)
                list(SUBLIST verts ${face} 9 tri)
                list(LENGTH tri var)
                if(${var} EQUAL 9)
                    draw_triangle(${tri} "${Esc}|-3${c}m${pixel}")
                endif()
                math(EXPR c "${c} + 1")
                if(c GREATER 7)
                    set(c 1)
                endif()
            endforeach()
        endif()
    endmacro()

    load_obj(${OBJ}.obj dataX dataY dataZ)

    set(rotation 0)
    set(running true)

    while(running)

        file(STRINGS cmake_buffer.txt data)
        file(WRITE cmake_buffer.txt "")

        set(framebuffer ${defaultbuffer})
        set(depthbuffer ${defaultdepth})
        foreach(in ${data})
            if(in STREQUAL "w")
                math(EXPR CAM_Z "${CAM_Z} + 16")
            elseif(in STREQUAL "a") 
                math(EXPR CAM_X "${CAM_X} - 16")
            elseif(in STREQUAL "s") 
                math(EXPR CAM_Z "${CAM_Z} - 16")
            elseif(in STREQUAL "d") 
                math(EXPR CAM_X "${CAM_X} + 16")
            elseif(in STREQUAL "e") 
                math(EXPR CAM_Y "${CAM_Y} + 16")
            elseif(in STREQUAL "q") 
                math(EXPR CAM_Y "${CAM_Y} - 16")
            elseif(in STREQUAL "t")
                set(running false)
            endif()
        endforeach()
        
        draw_mesh(
            dataX dataY dataZ
            "█"
            ${rotation}
        )
        math(EXPR rotation "${rotation} + 10")
        if(rotation GREATER 360)
            set(rotation 0)
        endif()

        execute_process(COMMAND tput cup 0 0)
        string(REPLACE "|-" "[" outstr ${framebuffer})
        message(${outstr})
    endwhile()

endif()