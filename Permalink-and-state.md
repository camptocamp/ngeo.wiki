```mermaid
graph TD;
    PSO[(Original Permalink State)];
    PS[(Permalink State)];
    CS[(Layer Tree State)];
    OC[Other Component]
    subgraph Login
    UL[On first login with private layers];
    end
    subgraph Permalink Component
    URL
    PC1[The UI];
    PC2[Set to the URL];
    end
    subgraph Layer Tree
    C1[Original permalink watcher];
    C2[Layer tree to permalink statew converter];
    C3[The UI];
    end    
    URL-->PSO;
    UL-->PSO;
    PS-->PC1;
    PS-->PC2;
    PSO-->C1;
    C1-->CS;
    CS-->C2;
    C2-->PS;
    OC-->CS;
    CS-->C3;
```