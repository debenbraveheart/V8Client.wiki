// V8_Client.cpp : Defines the entry point for the console application.
//


#include <iostream>

#include <stdlib.h>
#include <string.h>
#include <map>

#include "libplatform/libplatform.h"
#include "v8.h"

#pragma comment(lib, "winmm.lib")
#pragma comment(lib, "dbghelp.lib")
#pragma comment(lib, "shlwapi.lib")

#pragma comment(lib, "v8_base_0.lib")
#pragma comment(lib, "v8_base_1.lib")
#pragma comment(lib, "v8_libbase")
#pragma comment(lib, "v8_external_snapshot")
#pragma comment(lib, "v8_libplatform")
#pragma comment(lib, "v8_libsampler")
#pragma comment(lib, "icuuc.lib")
#pragma comment(lib, "icui18n.lib")
#pragma comment(lib, "inspector")

#pragma comment(lib, "libcurl_a.lib")
#define CURL_STATICLIB 1

using namespace std;

using namespace v8;

#pragma optimize("", off)

string ReadJsFile(char *filepath)
{
	std::ifstream t(filepath);
	
	std::string str((std::istreambuf_iterator<char>(t)),
		std::istreambuf_iterator<char>());

	return str;
}

#pragma optimize("", off)
#include "windows.h"

#include <curl\curl.h>

class XMLHttpRequest
{
public:
	XMLHttpRequest() {

	}

	int x, y;
};

void GetPointX(Local<String> property,
	const PropertyCallbackInfo<Value>& info) {
	Local<Object> self = info.Holder();
	Local<External> wrap = Local<External>::Cast(self->GetInternalField(0));
	void* ptr = wrap->Value();
	int value = static_cast<XMLHttpRequest*>(ptr)->x;
	info.GetReturnValue().Set(value);
}

void SetPointX(Local<String> property, Local<Value> value,
	const PropertyCallbackInfo<void>& info) {
	Local<Object> self = info.Holder();
	Local<External> wrap = Local<External>::Cast(self->GetInternalField(0));
	void* ptr = wrap->Value();
	static_cast<XMLHttpRequest*>(ptr)->x = value->Int32Value();
}

void GetPointY(Local<String> property,
	const PropertyCallbackInfo<Value>& info) {
	Local<Object> self = info.Holder();
	Local<External> wrap = Local<External>::Cast(self->GetInternalField(0));
	void* ptr = wrap->Value();
	int value = static_cast<XMLHttpRequest*>(ptr)->y;
	info.GetReturnValue().Set(value);
}

void SetPointY(Local<String> property, Local<Value> value,
	const PropertyCallbackInfo<void>& info) {
	Local<Object> self = info.Holder();
	Local<External> wrap = Local<External>::Cast(self->GetInternalField(0));
	void* ptr = wrap->Value();
	static_cast<XMLHttpRequest*>(ptr)->y = value->Int32Value();
}

void NewXMLHttpRequest(const v8::FunctionCallbackInfo<v8::Value>& args) {
	HandleScope scope(args.GetIsolate());

	// this bit should probably be cached somehow
	//Local<ObjectTemplate> point_template = ObjectTemplate::New(args.GetIsolate());
	//point_template->SetInternalFieldCount(1);

	printf("Is constructor call: %s\n", args.IsConstructCall() ? "yes" : "no");


	XMLHttpRequest * p = new XMLHttpRequest();
	args.This()->SetInternalField(0, External::New(args.GetIsolate(), p));
	args.GetReturnValue().Set(args.This());
}

int main(int argc, char* argv[]) {
	// Initialize V8.
	V8::InitializeICUDefaultLocation(argv[0]);
	V8::InitializeExternalStartupData(argv[0]);
	Platform* platform = platform::CreateDefaultPlatform();
	V8::InitializePlatform(platform);
	V8::Initialize();

	// Create a new Isolate and make it the current one.
	Isolate::CreateParams create_params;
	create_params.array_buffer_allocator =
		v8::ArrayBuffer::Allocator::NewDefaultAllocator();
	Isolate* isolate = Isolate::New(create_params);
	{
		Isolate::Scope isolate_scope(isolate);

		// Create a stack-allocated handle scope.
		HandleScope handle_scope(isolate);

		Local<ObjectTemplate> xml = ObjectTemplate::New(isolate);

		Local<FunctionTemplate> xml_constructor = FunctionTemplate::New(isolate, NewXMLHttpRequest);
		xml_constructor->InstanceTemplate()->SetInternalFieldCount(1);

		xml->Set(v8::String::NewFromUtf8(isolate, "XMLHttpRequest"), xml_constructor);

		xml_constructor->InstanceTemplate()->SetAccessor(String::NewFromUtf8(isolate, "x"), GetPointX, SetPointX);
		xml_constructor->InstanceTemplate()->SetAccessor(String::NewFromUtf8(isolate, "y"), GetPointY, SetPointY);

		Local<Context> context = Context::New(isolate, NULL, xml);

		// Enter the context for compiling and running the hello world script.
		Context::Scope context_scope(context);

		{
			TryCatch try_catch(isolate);
			
		
			string str = ReadJsFile("\\path\\MyMethods.js");

			Local<Script> compiled_script;

			Local<String> locString = String::NewFromUtf8(isolate, str.c_str(), NewStringType::kNormal).ToLocalChecked();

			if (!Script::Compile(context, locString).ToLocal(&compiled_script)) {
				
				//String::Utf8Value error(try_catch.Exception());
				printf("Logged: err\n");
				// The script failed to compile; bail out.
				exit(0);
			}

			// Run the script!
			Local<Value> result;
			if (!compiled_script->Run(context).ToLocal(&result)) {
				// The TryCatch above is still in effect and will have caught the error.
				//String::Utf8Value error(try_catch.Exception());
				//printf("Logged: %s\n", error);
				// Running the script failed; bail out.
				printf("\nUnable to run %s", result);
				exit(0);
			}

			// The script compiled and ran correctly.  Now we fetch out the
			// Process function from the global object.
			Local<String> funname =
				String::NewFromUtf8(isolate, "fun1", NewStringType::kNormal)
				.ToLocalChecked();
			
			Local<Value> fun_val;
			// If there is no fun1 function, or if it is not a function,
			// bail out
			if (!context->Global()->Get(context, funname).ToLocal(&fun_val))
			{
				OutputDebugStringA("\nDid not find the function");
				return false;
			}

			if (!fun_val->IsFunction())
			{
				OutputDebugStringA("\nIs not a function");
				return false;
			}
			// It is a function; cast it to a Function
			Local<Function> fun1 = Local<Function>::Cast(fun_val);

		
			// Invoke the process function, giving the global object as 'this'
			// and one argument, the request.
			/*const int argc = 1;
			Local<Value> argv[argc] = { request_obj };*/
			if (!fun1->Call(context, context->Global(), NULL, NULL).ToLocal(&result)) {
				//String::Utf8Value error(try_catch.Exception());
				//printf("Logged: %s\n", error);
				printf("\nfunction call failed");
				return false;
			}
			String::Utf8Value utf8(result);
			printf("%s\n", *utf8);
		}
	}
	// Dispose the isolate and tear down V8.
	isolate->Dispose();
	V8::Dispose();
	V8::ShutdownPlatform();
	delete platform;
	delete create_params.array_buffer_allocator;

	


	return 0;
}


//////////JS 
function fun1()
{
   var a = new XMLHttpRequest();
   return a.x;
}
