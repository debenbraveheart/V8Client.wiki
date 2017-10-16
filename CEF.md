libcef_dll_wrapper.lib : please go to cef binary directory

run> make -G "Visual Studio 14" ..

then build the libcef_dll_wrapper through visual studio 15



change in app properties:

c/c++:
	Code Generation
		change "runtime library" to /MTd or /MT
		
		enable funtion-level linking Yes(/Gy)
