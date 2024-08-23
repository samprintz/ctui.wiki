### Layout of urwid Elements

```mermaid
graph
  subgraph CFrame
    subgraph CFrameColumns
      CListView
      subgraph CDetailsView
        CDetailNav
        CDetailContent
      end
    end
    CFrameFooter
  end
```