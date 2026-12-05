```mermaid
flowchart LR
    subgraph Timeline["Commit timeline · current branch: master"]
        direction LR
        C1["405d8c2 · Dec 4, 2026<br/>some comment"] --> C2["646eabe · Dec 4, 2026<br/>new files added"]
        C2 --> C3["196a821 · Dec 5, 2026<br/>great!"]
    end

    subgraph Files["File history · commits affecting each file"]
        direction TB
        subgraph Readme["readme.md"]
            R["Added in 405d8c2<br/>Dec 4 · some comment"]
        end
        subgraph File1["new-file1.md"]
            F1["Added in 646eabe<br/>Dec 4 · new files added"]
        end
        subgraph File2["new-file2.md"]
            F2["Added in 646eabe<br/>Dec 4 · new files added"]
        end
        subgraph File3["new-file3.md"]
            F3A["Added in 646eabe<br/>Dec 4 · new files added"]
            subgraph LaterChanges["Later changes"]
                F3M["Modified in 196a821<br/>Dec 5 · great!"] --> Working["Uncommitted working-tree edit"]
            end
            F3A --> F3M
        end
        subgraph SvgFile["architectural-diagram.svg"]
            SVG["Untracked · no committed Git history"]
        end
    end

    C1 -. adds .-> R
    C2 -. adds .-> F1
    C2 -. adds .-> F2
    C2 -. adds .-> F3A
    C3 -. modifies .-> F3M

    classDef commit fill:#eaf2ff,stroke:#4267a9,color:#172033,stroke-width:2px
    classDef file fill:#effaf3,stroke:#38845a,color:#172033,stroke-width:2px
    classDef working fill:#fff4e5,stroke:#b87322,color:#172033,stroke-width:2px
    class C1,C2,C3 commit
    class R,F1,F2,F3A,F3M,SVG file
    class Working working
```

Solid arrows show commit order; dashed arrows show which commits affected each file.
