This document describes best practices for module development. This applies to any module written in the new Symfony Bundle style.

Module APIs
-----------

Module APIs are strictly and only for features you wish to expose at programming level to other modules. They are not for general helpers, for example as a helper in a controller.  Module APIs should generally not emit flash messages. Display of errors would be up to the controller. Use a logger instead for debugging purposes.

If an API fails a permission check, a PHP Exception should be emitted.

Parameter Validation
--------------------

As a rule of thumb, if a function/method/API receives an invalid argument (for example, a wrong type, or otherwise unusable argument), it should throw a PHP Exception, usually an `\InvalidArgumentException`.

If a function/method/API is able to continue execution after argument validation, then it should return something if appropriate or no return. If something unexpected happens, again it should throw a PHP Exception. Where possible use typehinting to reduce validation requirements.

Exceptions
----------

Exceptions must be thrown only at the exact point there the exception actually occurs. One may use a helper when so long as it returns the PHP Exception instance which can then be thrown, e.g.

    [php]
    function createExceptionHelper()
    {
        return new Exception();
    }

    if (false) {
        throw createExceptionHelper();
    }

Execution Flow
--------------

Zikula follows the HttpKernel workflow in all circumstances so no part of the code should perform a hard exit. Use PHP Exceptions to break flow or otherwise return a response object.

Controller Behaviour
--------------------

A controller must either return a `Response` or throw a PHP Exception. It should never stop the execution flow under any circumstances. 
