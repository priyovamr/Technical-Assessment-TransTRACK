add_executable(app.elf src/main.c)
target_link_options(app.elf PRIVATE -T linker.ld)