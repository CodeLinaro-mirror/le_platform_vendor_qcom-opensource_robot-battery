AM_CPPFLAGS = -Wall                             \
              `pkg-config --cflags dbus-1`      \
              -fexceptions                      \
              -I./inc

AM_LDFLAGS = `pkg-config --libs dbus-1`

requiredlibs = `pkg-config --libs dbus-1`

cpp_sources = src/battery_client.cpp

cpp_test_sources = src/battery_client.cpp \
                   src/battery_client_test.cpp 

bin_PROGRAMS = battery_client_test
battery_client_test_SOURCES = $(cpp_test_sources)
battery_client_test_CC = @CC@
battery_client_test_CPPFLAGS = $(AM_CPPFLAGS)
battery_client_test_LDFLAGS = $(AM_LDFLAGS)

# Build batteryclient.so
lib_LTLIBRARIES = libbattery_client.la
libbattery_client_la_CC = @CC@
libbattery_client_la_SOURCES = $(cpp_sources)
libbattery_client_la_CPPFLAGS = $(AM_CPPFLAGS)
libbattery_client_la_LDFLAGS = -shared -version-info 1:0:0