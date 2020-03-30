# Lazy Loading of Libraries

Various RAVEN features can use different libraries.  Some of these libraries can take noticeable time to load.  If they are only used for some inputs, they should be lazily loaded so they are not loaded for inputs that do not use them.