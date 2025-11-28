# 01 – Entity Configuration

Controls what the button targets.

## `entity`

Type: `string`  
Required: No  
Example:
```yaml
entity: light.kitchen
```

## `name`

Overrides HA display name.

```yaml
name: Kitchen Lights
```

## `show_name`

```yaml
show_name: true
```

## `show_state`

```yaml
show_state: true
```

## State Display Mode

UI option → CSS transform:

- capitalize  
- uppercase  
- lowercase  

```yaml
styles:
  state:
    - text-transform: uppercase
```
