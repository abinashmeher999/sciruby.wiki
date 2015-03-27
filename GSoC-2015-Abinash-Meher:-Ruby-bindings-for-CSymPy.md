Ruby bindings to the CSymPy C++ symbolic library  
================================================  
### Motivation ###
The motivation was to have a computer algebra system for Ruby. At the beginning, the idea was to use ruby wrapper for sage which uses Pynac [http://pynac.org/] for its symbolic manipulation (Pynac is a Python interfact to GiNaC (http://www.ginac.de/) and CLN), because it is much faster.  
However, from the benchmarks, CSymPy is much faster than Pynac. The reason Pynac is slower is probably because it uses Sage's GMP functionality. In case of CSymPy there is no Python being called from the C++ code. The code is entirely in C++. It was for this reason that there's no need to worry about any potential Python overhead. It also allows us to use it from other languages, with the help of wrappers.  
Another option was to wrap GiNaC directly, but CSymPy also seems to be a bit faster than GiNaC itself by now. The code has been designed in such a way so that one can play with various data structures and really make sure the code is fast.  
There is one small limitation however. Compared to GiNaC, CSymPy is missing specialized polynomial
manipulation and series expansion and pattern matching, all of which are being worked on and will get the functionality soon. Most part of it might get completed during this summer as part of GSoC projects.
Execution
---------
1. ***Tool to generate the wrappers***  
  There were many choices like *Ruby inline*, *Rice*, *FFI*, *SWIG* and *manually* using *Ruby C API* . From the first 3 FFI seems to be the fastest as benchmarked in [this](https://www.amberbit.com/blog/2014/6/12/calling-c-cpp-from-ruby/) link. However, with the FFI method, we get a segfault at runtime
while running Ruby tests (which we will be adding whatever tool we use). Here manual method is advantageous since it is compiled, so we immediately get a compile error on Travis if we change an interface in CSymPy, so we know we have to fix it, while merging the patch. It will be a huge comfort. Also, the manual method is preferred while dealing with a lot of pointers in the C++ code. Because either way we would end up doing as much work. Also the code is clearer in the manual method. With SWIG, C++ references are supported, but SWIG transforms them back into pointers, as mentioned [here](http://www.swig.org/Doc1.3/SWIGPlus.html#SWIGPlus_nn18). It's a feature that we might be needing some time later. So, going with the manual method seems the wisest.  

2. ***File structure***  
  Currently all the python wrappers are in a folder `csympy` under the root folder. The idea is to keep all the wrapper code at a single place, i.e. inside the `src` in separate folders like `src/c`, `src/python` and `src/ruby`. The same logic can be applied to other languages later like `src/julia`, etc.  
  Each folder can then be configured to a ready to install package like the python wrappers as a pip-package and the ruby wrappers as a gem.  

3. ***Exposing the C++ functions to C with `extern "C"`***  
  Ruby provides interfacing to only C functions. For that we need to expose the C++ code through `extern`. The functions can now be called from C. 
Let's take an example C++ class, using one header file (Test.hpp) for demonstration
  ```cpp
  //File: Test.hpp
  class Test {
      public:
          int testfunc();
          Test();

      private:
          int testint;
  };
  ```  
  and one implementation file (Test.cpp)
  ```cpp
  //File: Test.cpp
  #include <iostream>
  #include "Test.hpp"

  using namespace std;

  Test::Test() {
      this->testint = rand()%1000 ;
  }

  int Test::testfunc() {
      return this->testint;
  }
  ```
  This is how csympy is structured, C++ code that does the actual job.

  We will have some glue code. This code is something in-between C and C++. We will have one header file (TestWrapper.h, just .h as it doesn't contain any C++ code)
  ```cpp
  //File: TestWrapper.h
  #include <ruby.h>
  typedef void CTest;

  #ifdef __cplusplus
  extern "C" {
  #endif

  static VALUE test_alloc(VALUE self);
  static VALUE test_initialize(VALUE self)
  static VALUE test_testfunc(VALUE self);
  void test_delete(CTest *t);

  #ifdef __cplusplus
  }
  #endif
  ```
  and the function implementations (TestWrapper.cpp, .cpp as it contains C++ code):
  ```cpp
  //File: TestWrapper.cpp
  #include "TestWrapper.h"
  #include "Test.hpp"

  extern "C" {

      void test_delete(CTest *test) {
          Test *t = static_cast<Test *>(test);
          delete t;
      }

      static VALUE test_alloc(VALUE self) {
          Test *data = new Test();
          data = static_cast<CTest *>(data);
          return Data_Wrap_Struct(self, NULL, test_delete, data);
      }

      static VALUE test_testfunc(VALUE self) {
          Test * data;
          Data_Get_Struct(self,Test,data);
          return INT2NUM(data->testfunc());
      }

      static VALUE test_initialize(VALUE self) {
          //nothing to do in this case
          return self;
      }
  }
  ```  
  These are the wrappers that expose the C++ functions to C.

4. ***Writing the extensions with Ruby C API***  
  Since the Ruby interpreter is implemented in C, its API can be used. This is called the Ruby C API. It can be accessed with the inclusion of a single file `#include <ruby.h>`.  
> "Everything you can do in Ruby, you can also do using [the] C API"

  ruby.h contains all the datatypes, C functions and MACRO definitions to be able to interface C/C++ with Ruby.  
  Every Ruby type/class is a `VALUE` C type. VALUE is a just a `uintptr_t` C type, or `void*` to simplify things. There is also another type representing Ruby symbols (like `:my_symbol`), this is the C type `ID`. Ruby C API also defines a bunch of handful C constants defining standard Ruby objects.  
  There are macros defined to convert the C types to the ruby types. Rest all are C functions that define modules, classes, and their instance and class methods. There are also functions to raise exceptions.  
  With some more effort, even threading can be implemented.  
  See [The Definitive Guide to Ruby's C API](http://silverhammermba.github.io/emberb/c/) for more details.  
  For example, doing this for the `Test` class we get.  
  ```cpp
  //File: ruby_TestWrapper.c
  #include <ruby.h>
  #include "TestWrapper.h"

  static VALUE m_testmodule;
  static VALUE c_test;

  void Init_testmodule() {  //this is called when we call require 'testmodule' in ruby
      m_testmodule = rb_define_module("TestModule");
      c_test = rb_define_class_under(m_testmodule,"Test",rb_cObject);

      rb_define_alloc_func(c_test, test_new);
      rb_define_method(c_test, "initialize", test_initialize, 0);
      rb_define_method(c_test, "testfunc", test_testfunc, 0);
  }
  ```
  I will be following the documentation for this from [README.EXT](https://github.com/ruby/ruby/blob/trunk/README.EXT). Also the [Chris Lalance's blog](http://clalance.blogspot.in/2011/01/writing-ruby-extensions-in-c-part-1.html).  
  

5. ***`mkmf` and `extconf.rb`***
  The extconf.rb configures a Makefile that will build our extension based. The extconf.rb must check for the necessary functions, macros and shared libraries your extension depends upon. The extconf.rb must exit with an error if any of these are missing. It `require`s the `mkmf` or the MakeMakefile module for that matter.
  ```ruby
require 'mkmf'

#Gives the ability to easily use alternate compilers to build the extension
RbConfig::MAKEFILE_CONFIG['CC'] = ENV['CC'] if ENV['CC']

extension_name = 'csympy'

#Check to see if the csympy library required to build this extension exists.
#Typically, we would want to use libcsympy installed, including the header files
unless pkg_config('libcsympy')
        raise "libcsympy not found"
end

have_func('useful_function', 'libcsympy/lib.h')#if found, will define a HAVE_USEFUL_FUNCTION in extconf.h
have_type('useful_type', 'libcsympy/lib.h')#if found, will define a HAVE_TYPE_USEFUL_TYPE in extconf.h

#creates the header file extconf.h, based on the results from all of the previous have_*() functions.
#The extconf.h file will be included by all of the C files in the project 
#to gain access to the HAVE_* macros that extconf defines.
create_header

create_makefile(extension_name)
```
6. ***Data structures in CSymPy***   
  CSymPy uses some STL data types like `std::vector` and `std::map`. These map cleanly to the `Array` and `Hash` in Ruby.  

  We will only need to interface the data between both of them only in the case of when the underlying C++ functions return these data types, not when they are used as member variables. Because we are passing the objects as simple pointers of type `void *` and again casting them (either `static_cast` or `reinterpret_cast`) back to the object inside the C function call implementation. Assuming all the member variables of the class are private and interacts only with methods, there is no need to worry about having a similar internal structure as the C++ one in Ruby. We just have to worry about interfacing the member functions. Even if the corresponding implementation of the data types in Ruby turns out to be slow, we won't be affected by it, except when a new similar large data type is to be made to be returned.  

  So, we are not losing out on speed that CSymPy offers.  

  *Please see [Part-9](http://clalance.blogspot.in/2011/01/writing-ruby-extensions-in-c-part-9.html) and [Part-10](http://clalance.blogspot.in/2011/01/writing-ruby-extensions-in-c-part-10.html) of this blog for more information about interfacing `Array`s and `Hash`s.*

7. ***Exception Handling***  
  All the C++ code that is to be interfaced will have to be wrapped with a C function first, to be used with the Ruby C API. However in C, there doesn't seem to be a way to handle the exceptions that the underlying C++ code might throw. Therefore all the exceptions will have to be handled in the underlying C++ code itself. Since the ruby C API defined exceptions can also be called from C++ the idea is to catch the exceptions from the underlying C++ code and rethrow it with `rb_raise` after copying the required information from the exception passed. This is possible beacause they are compiled with a cpp compiler. For example, let's say that the member function `Test::test_func()` throws an exception. This is how we will be changing the `TestWrapper.cc` file
  ```cpp
  //the previous function definition of test_testfunc will be replaced by
  static VALUE test_testfunc(VALUE self) {
      try{
          Test * data;
          Data_Get_Struct(self,Test,data);
          return INT2NUM(data->testfunc());
      }catch(ExceptionClass1 e1){
          VALUE exception;
          //Copy the required information from e1
          //to exception;
          exception=rb_exc_new2(rb_eException, "Error message");
          rb_iv_set(exception, "@additional_info",
                   rb_str_new2("information from e1"));
          rb_exc_raise(exception);
      }
  }
  ```
 
8. ***Garbage Collection***  
  Ruby 2.1 introduced a generational garbage collector (called RGenGC). RGenGC (mostly) keeps
compatibility.
Generally, the use of the technique called [write barriers](http://en.wikipedia.org/wiki/Write_barrier) is required in extension libraries for
generational GC (http://en.wikipedia.org/wiki/Garbage_collection_%28computer_science%29). RGenGC
works fine without write barriers in extension libraries. However, caring about write barrier can improve the performance of the GC.  
  But we won't need to if we are using built-in types from Ruby C API. Most built-in types support write barrier. If we are using the `T_DATA` datatype from ruby, which doesn't have write barriers, we might have to write one. But that is strongly discouraged since writing write barriers are easy to introduce critical bugs and there is too much risk associated with it. We won't use `T_DATA` unless there's no other way.  
    For this to work properly it's advised [*not to touch the pointers directly*](http://docs.ruby-lang.org/en/2.1.0/README_EXT.html#label-Don-27t+touch+pointers+directly). Rather use the C-API's methods to acquire pointers to the internal data structures.  
  We will have to find a way to make this work with the `RCP` either the csympy implementation or `Teuchos` one.

9. ***Ruby Interface***  
  This is a crucial factor when it comes to writing a library for ruby. This project may not involve writing complete library but also it doesn't involve writing only the extensions. This also incorporates designing a proper interface that suits the style of coding in Ruby. Again, this can't be achieved at once, but will require feedback from people who use the wrappers. I would like to have the wrappers have a rubyish interface. However, This is a long term process. My first goal would be to clone the C++ wrappers as faithfully as I can, and then second would be to improve upon the base design, incorporating things like blocks, procs, mixins, named methods, etc. that are characteristic of ruby. The latter might require writing additional classes. For the time being, I will follow the ruby convention of naming the methods and variables (e.g. ending with `?`, etc.).  
    
10. ***Making this a gem***  
  Making this available as a gem will make it very easy to install. The ease of installation can be very important factor when it comes to user engagement. User will have the choice if he wants to install the wrappers along with csympy or only the wrappers(in case he has csympy already). A check can be included to automate this. We will also need a functionality to just compile the extensions separately than the library.

### Tools I am going to use ###
  I am using a system dual-booted with Ubuntu 14.04.2 LTS and Windows 8.1. Following are the configurations on my machine  
```bash
abinashmeher999@JARVIS:~$ ruby --version
ruby 2.0.0p481 (2014-05-08 revision 45883) [x86_64-linux]
abinashmeher999@JARVIS:~$ gem --version
1.8.23
abinashmeher999@JARVIS:~$ rake --version
rake, version 10.0.4
abinashmeher999@JARVIS:~$ rspec --version
3.2.2
abinashmeher999@JARVIS:~$ bundle --version
Bundler version 1.3.5
abinashmeher999@JARVIS:~$ rdoc --version
rdoc 3.9.5
abinashmeher999@JARVIS:~$ rvm --version
rvm 1.26.10 (latest) by Wayne E. Seguin <wayneeseguin@gmail.com>, Michal Papis <mpapis@gmail.com> [https://rvm.io/]
```
I am using RVM to manage the ruby versions in my system. Besides that, I will be using vim as my primary text editor. Apart from that I will be using the following
- **Rake-compiler**  
  rake-compiler is a set of rake tasks for automating extension building. Rake eases the process of making extensions by its `'rake/extensiontask'`. If a proper project structure is followed, generating extensions requires only a few lines of code.
- **RSpec**  
  RSpec tests it the way a developer would like it to, to make sure all works as he intended them. More like the unit tests. Whereas, Cucumber tests it the way a client/consumer would expect from the software. Like the integration tests. Most of the places, people suggest that both go hand in hand. But since the underlying C++ code is tested elsewhere, integration testing won't be needed.
- **Bundler**  
  Bundler provides a consistent environment for Ruby projects by tracking and installing the exact gems and versions that are needed. It ensures that the gems you need are present in development, staging, and production.  
- **RDoc**  
  For documentation of code and tests. I would also like to look into to generate ri(ruby interactive) documentation if time permits.
  

Timeline (tentative)
--------------------

#### Community Bonding period (27th April - 24th May) and Week 1  
  - I don't know everybody yet, neither did I get enough time to know at least a few developers in the community before the application. This will be a great time to get to know everybody and the fellow students. My summer vacation will start from 29th of April.  

#### Week 2 
  - I can get up to speed by reading the documentation and getting to know the practices followed in the community. I will also use this time to read the documentation for the tools I will be using, so that I am aware of the best way to achieve the result and make informed decisions. 

#### Week 3  
  - Task will be to make the header files, that contain the C function prototypes with `extern "C"`, the C wrappers. These will go to the folder `src/c`. 
  - Documentation of the above functions. 

#### Week 4  
  - Task will be to write the header files, that contain the C function prototypes for the Ruby wrappers, these will not be the same as the earlier ones since these will use the Ruby C API. These will go to the folder `src/ruby`. 
  - Documentation of the wrappers. 

#### Week 5
  - Writing the function definition for the declarations in the header files for the pure C wrappers. I am still to come up with handling exceptions in pure C wrappers. 
  - Documenting it on the go. 
 
#### Week 6
  - Writing the implementations/function declarations for the ruby wrapper header files in `src/ruby`. Having proper exception handling along with the guarantee they provide.
  - Documenting the implementation, exception handling and the guarantees. 

#### Week 7
  - Writing the actual Ruby wrappers in the `Init_csympy` method. Defining module, classes and methods.
  
#### Week 8
  - Configuring the `extconf.rb` using `FLANN`'s `extconf.rb` as a model.
  - Exhaustively cover all the `rake` tasks that would be needed for the building of extensions and the tests.

#### Testing and Week 9
  - Find any problems (if there) in compilation of extensions, fix them and make sure the extensions are being built.  
  - Integrating making of ruby extensions from `cmake`, by invoking `rake` from `cmake`.

#### Testing and Week 10 
  - Writing and carrying out tests using RSpec.
  - Making sure garbage collection works properly. Finding and fixing memory leaks.
  - Might need to go back to make some changes to accommodate the coding style in ruby.  

#### Week 11
  - Packaging the code in a gem
  - Make it ready for publication to the rubygems.

#### Buffer Period and Week 12 and 13
  - cleaning up the code, fixing bugs, documentation
  - addition of more tests, examples and everything that's pending
  - Make sure the installation works on all systems

#### Note: 
  During the whole GSoC, I will be blogging weekly about my progress and experience at [this blog](https://codeandquote.wordpress.com/).

#### Post GSoC
  - I will try to write some benchmarks for the ruby wrappers if the time permits and any of the buffer period in still left.
  - I will try to include the functionality that csympy currently lacks but will most likely get as a result of the GSoC. I will be able to contribute during my semester, but not as effectively as during the summer. This could be completed by end of winter(December) holidays.  

### Relevant Issues/ Discussions and References  
https://groups.google.com/forum/#!topic/sciruby-dev/vIgrXnI5eq8  
https://groups.google.com/forum/#!topic/sciruby-dev/iVRxZX4m7cU/discussion  