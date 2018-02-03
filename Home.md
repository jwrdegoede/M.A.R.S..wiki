Welcome to the M.A.R.S. wiki!

**Sorry** to ask help here but I do not find the issues tab...

Can you help me with the following compilation error ?

Thank you.

    steve@ORDI-CERONNE:/home/arthaud/M.A.R.S.$ cmake .
    -- The C compiler identification is GNU 5.4.0
    -- The CXX compiler identification is GNU 5.4.0
    -- Check for working C compiler: /usr/bin/cc
    -- Check for working C compiler: /usr/bin/cc -- works
    -- Detecting C compiler ABI info
    -- Detecting C compiler ABI info - done
    -- Detecting C compile features
    -- Detecting C compile features - done
    -- Check for working CXX compiler: /usr/bin/c++
    -- Check for working CXX compiler: /usr/bin/c++ -- works
    -- Detecting CXX compiler ABI info
    -- Detecting CXX compiler ABI info - done
    -- Detecting CXX compile features
    -- Detecting CXX compile features - done
    -- Found OpenGL: /usr/lib/i386-linux-gnu/libGL.so  
    -- Found PkgConfig: /usr/bin/pkg-config (found version "0.29.1") 
    -- Checking for modules 'sfml-audio>=2.0;sfml-graphics>=2.0;sfml-window>=2.0;sfml-system>=2.0'
    --   Found sfml-audio, version 2.0.0
    --   Found sfml-graphics, version 2.0.0
    --   Found sfml-window, version 2.0.0
    --   Found sfml-system, version 2.0.0
    
    Summary:
      CMAKE_SYSTEM_NAME = Linux
      WIN32 = 
      UNIX = 1
      APPLE = 
      CMAKE_BUILD_TYPE = 
      CMAKE_INSTALL_PREFIX = /usr/local
      CMAKE_OSX_ARCHITECTURES = 
      CMAKE_OSX_SYSROOT = 
      CMAKE_OSX_DEPLOYMENT_TARGET = 
      CMAKE_GENERATOR = Unix Makefiles
      SFML_INCLUDE_DIR = 
      SFML_LIBRARIES = sfml-audio;sfml-graphics;sfml-window;sfml-system
      OPENGL_INCLUDE_DIR = /usr/include
      OPENGL_LIBRARIES = /usr/lib/i386-linux-gnu/libGLU.so;/usr/lib/i386-linux-gnu/libGL.so
      XRANDR_LIBRARY = 
      FRIBIDI_LIBRARY = /usr/lib/i386-linux-gnu/libfribidi.so
      TAG_LIBRARY = /usr/lib/i386-linux-gnu/libtag.so
    
    -- Configuring done
    -- Generating done
    -- Build files have been written to: /home/arthaud/M.A.R.S.
    steve@ORDI-CERONNE:/home/arthaud/M.A.R.S.$ make
    [  1%] Linking CXX executable ../marsshooter
    CMakeFiles/marsshooter.dir/Media/text.cpp.o : Dans la fonction « text::(anonymous namespace)::drawText(sf::String const&, Vector2f const&, float, int, Color3f const&, float, sf::Font*) » :
    text.cpp:(.text+0x447) : référence indéfinie vers « sf::RenderStates::RenderStates(sf::BlendMode) »
    collect2: error: ld returned 1 exit status
    src/CMakeFiles/marsshooter.dir/build.make:5090 : la recette pour la cible « marsshooter » a échouée
    make[2]: *** [marsshooter] Erreur 1
    CMakeFiles/Makefile2:85 : la recette pour la cible « src/CMakeFiles/marsshooter.dir/all » a échouée
    make[1]: *** [src/CMakeFiles/marsshooter.dir/all] Erreur 2
    Makefile:149 : la recette pour la cible « all » a échouée
    make: *** [all] Erreur 2