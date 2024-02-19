# Makefile.am - Automake script for battery service

AM_CPPFLAGS = -Wall                             \
              `pkg-config --cflags dbus-1`      

requiredlibs = `pkg-config --libs dbus-1`

cpp_sources = src/battery_server.cpp
bin_PROGRAMS =  battery_service
battery_service_SOURCES = $(cpp_sources)
battery_service_CC = @CC@
battery_service_LDFLAGS = `pkg-config --libs dbus-1`