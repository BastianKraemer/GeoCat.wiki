# GeoCat Roadmap

## Architecture

The current version of GeoCat should work fine any you can collect some experience how GeoCat works, but for future releases there should be a redesign of the architecture before we introduce new features.

In the first step the jQuery Mobile Framework has to be replaced by something else. This has several reasons:

- There haven't been any contributions to the [jQuery Mobile GitHub project](https://github.com/jquery/jquery-mobile) during the last year
- jQuery Mobile doesn't fit the requirements of GeoCat anymore. This is visible in the source code as well, there are several workarounds needed to realize features like changing the current page without losing the page state. 
- The whole library has a size of nearly 350 kB, I think there is a possibility to realize the same features with much less code.

But there are some other things that should be improved some day: For example to make a real REST-API out of the PHP-Backend.

## Further development

As you may have read, GeoCat was started as a student project. Now this module is done and for the next time there won't be any further development of GeoCat.
