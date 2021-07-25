<!--
var arr = []; 
document.querySelector('.preview-content,.markdown-body').querySelectorAll('h1,h2,h3,h4,h5,h6').forEach(e => arr.push({type: e.tagName, value: e.innerText.trim() }));
var md = '| Contents |\n| -- |\n' + (arr.map(i => ({
    ...i,
    indent: parseInt(i.type.replace('H', '')) - 1,
    href: '#' + i.value.toLowerCase().replace(/[^a-z\ ]/gi, '').replace(/[\ ]/gi, '-')
})).map((i, ix) => ({
    ...i,
    line: `| ${Array.from(Array(i.indent)).map(_ => '&nbsp;&nbsp;').join('')}${i.indent > 0 ? '&#8627;' : ''}[${i.indent == 0 ? `${ix + 1}.` : ''} ${i.value}](${i.href}) |`
})).map(i => i.line).join('\n'));
window.prompt('Markdown', md)
-->
| Contents |
| -- |
| [1. Root Paths](#root-paths) |
| [2. Precompiled dll](#precompiled-dll) |
| [3. Lua](#lua) |
| [4. JavaScript](#javascript) |

This page will help you start making modifications of your own.

To create a patch time modifications, you would add files to the relevant section of [OTAPI.Scripts](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/OTAPI.Scripts) or your would create your own [ModFramework Module](https://github.com/DeathCradle/Open-Terraria-API/tree/upcoming/examples).

To create a runtime modifications you would typically drop in a file to the appropriate loader folders as described in the sections below.

# Root Paths

To find these paths refer to the appropriate platform below:

| Platform | Root folder |
| ---- | ---- |
| Cross Platform Server (PC & Mobile) | `<extracted folder>/` |
| OSX Client | `/Applications/Terraria.app/Contents/otapi/`|
| Steam | `<steamlibraryfolder>/steamapps/common/Terraria/otapi` |

# Precompiled dll

If you wish to manage your own .csproj plugin, you can drop ModFramework runtime plugins into the following directory:

`/modifications/`

Valid paths:
<br />
`/modifications/ModFramework/Modules.CSharp.dll`

# Lua

For Lua lovers, open the following directory in Visual Studio code. Files in this directory have save watchers, so the script will be reloaded when you make changes and save the file.

`/lua/`

Valid paths:
<br />
`/lua/patch_xyz.lua`

# JavaScript

For JavaScript lovers, open the following directory in Visual Studio code. Files in this directory have save watchers, so the script will be reloaded when you make changes and save the file.

`/clearscript/`

Valid paths:
<br />
`/clearscript/patch_xyz.js`
<br />
`/clearscript/patch/index.js`
<br />
