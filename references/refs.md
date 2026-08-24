# Reference Lookup: Steps & Examples

Search products, actions, best practices, and data structures with curl + grep. See the "Step 1" section of SKILL.md for the entry points and structure.

## Discover the product

Determine the corresponding tccli service name (e.g. cvm, cbs).

```sh
curl -s https://cloudcache.tencentcs.com/capi/refs/services.md | grep "Cloud Virtual Machine"
```

Reference output:

```
[cvm](service/cvm/index.md) | Cloud Virtual Machine | 2017-03-12 | ...
```

## Search product best practices

First check whether a best practice matches the current scenario.

```sh
curl -s https://cloudcache.tencentcs.com/capi/refs/service/cvm/practices.md | grep reinstall
```

## Search actions

If no best practice covers it, search the product's action list (the action name is tccli's `<Action>`).

```sh
curl -s https://cloudcache.tencentcs.com/capi/refs/service/cvm/actions.md | grep "resize\|disk"
```

## Read the action documentation

Confirm parameters, regions, and version (tccli generally matches the version automatically):

```sh
curl -s https://cloudcache.tencentcs.com/capi/refs/service/cvm/action/ResizeInstanceDisks.md
```

## Read data structures

Data structures referenced in the docs can be looked up further:

```sh
curl -s https://cloudcache.tencentcs.com/capi/refs/service/cvm/model/SystemDisk.md
```

> Note: the reference cache is primarily written in Chinese. When grepping, try both English and Chinese terms (e.g. `重装` for "reinstall", `磁盘` for "disk") if the English keyword returns nothing.
