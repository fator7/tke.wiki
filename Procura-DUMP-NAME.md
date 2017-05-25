```ABL

def var c-lista-dump as char no-undo label "Lista Dump" format "x(50)".
def var c-lista-disp as char no-undo.
def var c-entry      as char no-undo.
def var i-cont       as int  no-undo.

update c-lista-dump with view-as dialog-box three-d frame f-a.

do i-cont = 1 to num-entries(c-lista-dump):
    c-entry = entry(i-cont, c-lista-dump).
    find first _file no-lock where
               _file._tbl-type  = "T"     and
               _file._dump-name = c-entry no-error.
    if avail _file then do:
        disp _file._dump-name
             _file._file-name
             with view-as dialog-box three-d width 200 frame f-b down.
        down with frame f-b.
        pause.
    end.
    else
        c-lista-disp = c-lista-disp + ',' + c-entry.
end.
c-lista-disp = trim(c-lista-disp, ',').


if c-lista-disp <> "" then
    MESSAGE "Está disponivel" skip(1)
            c-lista-disp
        VIEW-AS ALERT-BOX INFO BUTTONS OK.


```