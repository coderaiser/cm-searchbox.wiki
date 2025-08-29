Welcome to the cm-searchbox wiki!

if you want open the relace dialog directly by the keys "cmd-alt-f",you should add following codes in searchbox.js

```js   

    CodeMirror.defineOption('searchbox', false, function(cm) {
        cm.addKeyMap({
            'Ctrl-F': function() {
                if (!Search)
                    Search  = new SearchBox(cm);
                
                Search.show();
            },
            
            'Esc': function() {
                if (!Search || !Search.isVisible())
                    return CodeMirror.Pass;
                    
                Search.hide();
                
                if (typeof event !== 'undefined')
                    event.stopPropagation();
            },
            
            'Cmd-F': function() {
                if (!Search)
                    Search  = new SearchBox(cm);
                
                Search.show();
            },
            'Cmd-Alt-F': function() {
                if (!Search){
                	Search  = new SearchBox(cm);
                }
                Search.show(null,true);
            }
        });
    });
```