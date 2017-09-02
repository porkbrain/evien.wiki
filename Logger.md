**Logger is going to be removed soon.**

## Filesystem
`module_dir = ./modules/logger`

`config_dir = ./config/modules/logger.js`

## Config
Enables/disables logger.

    LOGGER_ENABLED=true

Allowed values sorted by highest level: `error`, `success`, `note`. Log renders if `LOGGER_LEVEL` is of same or lower level.

    LOGGER_LEVEL=note

## Usage
    Logger.error()
    // 23 Aug 2017 19:08:24 Error

    Logger.note('I am a note.')
    // 23 Aug 2017 19:08:24 Note
    // I am a note

    Logger.success({
       object: 'Object',
       number: 123
    })
    // 23 Aug 2017 19:08:24 Success
    //   object
    //     'Object'
    //   number
    //     123
## Changes
> 1.0.0 Array and object printing added
> 1.0.0 Logger introduced