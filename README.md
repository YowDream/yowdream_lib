---
description: One library for every yowdream script on FiveM and RedM.
icon: cube
---

# yowdream_lib

This library gives you a framework bridge, safe networking, money and item transactions, twelve player interfaces, a western set of its own for RedM, and a set of everyday functions, all behind one global named `yd`.

| | |
|---|---|
| Games | FiveM and RedM |
| Frameworks | ESX, Qbox, QBCore, ox_core, RSG, VORP, or none (standalone) |
| Inventories | ox_inventory, qb-inventory, rsg-inventory, vorp_inventory, ESX built-in |
| Data transactions | [oxmysql](https://overextended.dev/docs/oxmysql), on both games. See [Data transactions with oxmysql](framework/transactions.md#data-transactions-with-oxmysql) |
| Works with | [ox_target](fivem/target.md), [ox_fuel](fivem/fuel.md), [ox_doorlock](fivem/doors.md). All optional |
| Needs | OneSync and Lua 5.4. RedM needs a client from August 2026 or newer |

## Where to start

<table data-view="cards">
  <thead>
    <tr>
      <th width="48"></th>
      <th></th>
      <th></th>
      <th data-hidden data-card-target data-type="content-ref"></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><i class="fa-plug"></i></td>
      <td><strong>Framework</strong></td>
      <td>One set of functions for players, money and items, whatever framework the server runs.</td>
      <td><a href="framework/README.md">Framework</a></td>
    </tr>
    <tr>
      <td><i class="fa-network-wired"></i></td>
      <td><strong>Networking</strong></td>
      <td>Events and callbacks that check what a client sends.</td>
      <td><a href="networking/README.md">Networking</a></td>
    </tr>
    <tr>
      <td><i class="fa-window-maximize"></i></td>
      <td><strong>Interface</strong></td>
      <td>Windows, menus and prompts in the style that each player chose.</td>
      <td><a href="interface/README.md">Interface</a></td>
    </tr>
    <tr>
      <td><i class="fa-desktop"></i></td>
      <td><strong>Client</strong></td>
      <td>Everyday functions for client scripts.</td>
      <td><a href="client/README.md">Client</a></td>
    </tr>
    <tr>
      <td><i class="fa-code"></i></td>
      <td><strong>Shared</strong></td>
      <td>Functions that work on the client and the server.</td>
      <td><a href="shared/README.md">Shared</a></td>
    </tr>
    <tr>
      <td><i class="fa-server"></i></td>
      <td><strong>Server</strong></td>
      <td>Database, permissions, commands, logs and vehicles.</td>
      <td><a href="server/README.md">Server</a></td>
    </tr>
    <tr>
      <td><i class="fa-car"></i></td>
      <td><strong>FiveM</strong></td>
      <td>Designs, settings and functions that only FiveM has.</td>
      <td><a href="fivem/README.md">FiveM</a></td>
    </tr>
    <tr>
      <td><i class="fa-horse"></i></td>
      <td><strong>RedM</strong></td>
      <td>Designs, settings and functions that only RedM has.</td>
      <td><a href="redm/README.md">RedM</a></td>
    </tr>
  </tbody>
</table>

{% hint style="info" %}
Using a function on the wrong game is an error that says so. A script for both games asks `yd.game` first.
{% endhint %}

## Installation <a href="#installation" id="installation"></a>

{% stepper %}
{% step %}
### Add the folder

Put the folder in `resources` and keep the name `yowdream_lib`. A renamed copy stops itself and prints the reason.
{% endstep %}

{% step %}
### Start it in the right order

Start it after your framework and inventory, and before your scripts.

```cfg
set onesync on

ensure oxmysql            # for yd.db and database transactions
ensure es_extended        # or qbx_core, qb-core, ox_core, vorp_core, rsg-core
ensure ox_inventory
ensure yowdream_lib
ensure yowdream_shop
```
{% endstep %}

{% step %}
### Allow permissions

`yd.acl`, and `yd.addCommand` with a `restricted` group, change server permissions. Allow that for the library and for each script that uses them:

```cfg
add_ace resource.yowdream_lib command allow
add_ace resource.yowdream_shop command allow
```
{% endstep %}
{% endstepper %}

## Usage

Add the loader to the `fxmanifest.lua` of your script.

{% code title="fxmanifest.lua" %}
```lua
fx_version 'cerulean'
game 'gta5'
lua54 'yes'

dependency 'yowdream_lib'
shared_script '@yowdream_lib/init.lua'

client_script 'client.lua'
server_script 'server.lua'
```
{% endcode %}

You can now use `yd` on the client and the server. Nothing loads until you first use it, so unused functions cost nothing. A misspelt name is an error with that name in it.

```lua
if yd.game == 'redm' then print('running on RedM') end
```

The global has a few fixed values:

- `yd.game`: `'fivem'` or `'redm'`
- `yd.side`: `'client'` or `'server'`
- `yd.resource`: `string`, the name of your resource
- `yd.name`: `string`, always `yowdream_lib`

## Configuration

Settings that belong to one server go in `server.cfg`.

```cfg
setr yowdream_lib:framework "auto"          # auto, esx, qbox, qbcore, ox, rsg, vorp, standalone
setr yowdream_lib:locale "en"               # language file in locales/
setr yowdream_lib:log "info"                # error, warn, info, debug
setr yowdream_lib:callbackTimeout 15000     # ms
```

Default styles, positions and keys are in `config.lua`.

- `framework`: `string`. The same choice as the convar above. The convar wins.
- `ui`: `table`. The interface settings of a new player on FiveM. See [FiveM designs](fivem/designs.md).
- `rui`: `table`. The same for RedM. See [RedM designs](redm/designs.md).
- `radialKey`, `interactKey`, `interactAltKey`, `cancelKey`: `string`. Default keys.
- `maxPins`: `number`. How many interaction dots may be on screen at once. Default: `6`
- `interactLookAt`: `boolean`. Interactions open only for what the player looks at. Default: `false`
- `interactWallCheck`: `boolean`. Hides interactions behind a wall. `true` costs more performance than `false`, see [Wall check and performance](interface/interaction.md#wall-check-and-performance). Default: `true`
- `maxAmount`: `number`. The largest single amount that a money function accepts.

## Icons <a href="#icons" id="icons"></a>

Interface functions take [Font Awesome Free](https://fontawesome.com/search?o=r&m=free) icons.

- `'car'`: a solid icon by its short name
- `'fa-regular fa-bell'` or `'fab fa-discord'`: full class names, for regular and brand icons
- `'https://...'` or `'nui://...'`: an image

## A complete example

A shop that works on every framework without a change.

{% tabs %}
{% tab title="server.lua" %}
```lua
local prices = { bread = 5, water = 3 }

yd.callback.register('yowdream_shop:buy', {
    args = { 'string', { type = 'integer', min = 1, max = 20 } },
    limit = { 1, 3 },
    distance = { vec3(24.5, -1345.6, 29.5), 5.0 },
}, function(src, item, amount)
    local price = prices[item]
    if not price then return false, 'unknown_item' end

    return yd.transaction(src, {
        take = { money = { cash = price * amount } },
        give = { items = { { name = item, count = amount } } },
        reason = 'shop',
    })
end)
```
{% endtab %}

{% tab title="client.lua" %}
```lua
yd.interact.addCoords({
    coords = vec3(24.5, -1345.6, 29.5),
    options = {
        {
            label = 'Buy bread', icon = 'bread-slice',
            quantity = { min = 1, max = 20 },
            onSelect = function(data)
                local ok, reason = yd.callback.await('yowdream_shop:buy', 'bread', data.quantity)
                yd.notify({ type = ok and 'success' or 'error', description = ok and 'Enjoy your meal.' or reason })
            end,
        },
    },
})
```
{% endtab %}
{% endtabs %}

## Building the interface

The library comes ready to use. You only need this when you change the files in `web/src`.

{% stepper %}
{% step %}
### Look at it in your browser

```bat
cd yowdream_lib\dev
bun run start
```

The first start installs what it needs, then `http://localhost:3000` opens. Choose FiveM or RedM at the top of the panel. Changes show at once.
{% endstep %}

{% step %}
### Write the files for the game

```bat
cd yowdream_lib\web
bun install
bun run build
```
{% endstep %}
{% endstepper %}
