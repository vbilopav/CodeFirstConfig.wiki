## Configuration attributes

### `ConfigSettings` 
_attribute on properties and fields_

- `Required` - True to force field or property to be configured from file or database. Default if false.

- `ExecuteAfterSet` - True to trigger event after value was set on that field or property. Default if false.

- `ExecuteBeforeSet` - True to trigger event before value was set on that field or property. Default if false. 

### `ConfigComment`
_attribute on classes, properties or fields_

- `Comment` - Comment text that will be written to configuration file in form of comment for that class, property or field.

### `ConfigKeySerializeLevel`
_attribute on classes, properties or fields_
 
- `Level` - Level that key will be written to configuration file. By default keys are written in full dotted notation e.g. "´Namespace1.Namespace2.ClassName´". This attribute indicates how many parts in dotted notation will every key on that particular configurable class will be serialized to configurable class. If it is for example 1 - only class name will be written as key.

## Configuration events

### `OnAfterSet`
### `OnBeforeSet`
### `OnModelConfigured`
### `OnError`