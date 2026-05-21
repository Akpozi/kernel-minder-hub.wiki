```mermaid
flowchart LR

    %% ========= External systems =========
    TAF[TAF]
    GitLab[GitLab<br/>Processor Repo]
    DBX[Databricks]

    %% ========= Core infra =========
    subgraph Infra["ARTEFACT Infrastructure"]

        S3Raw["S3 Raw Artefact"]

        Glacier["S3 Glacier"]

        Lambda["Lambda Trigger"]

        ECS["ECS Fargate<br/>Processor"]

        ECR["ECR"]

        S3Proc["S3 Processed<br/>Parquet / JSON"]

        %% Internal flows
        S3Raw -->|Archive Policy| Glacier
        Glacier -.->|Future Restore Policy| S3Raw

        S3Raw -->|S3 Event| Lambda
        Lambda -->|ecs:RunTask| ECS

        ECR -->|Pull Image| ECS

        ECS -->|Processed Output| S3Proc
    end

    %% ========= External flows =========
    TAF -->|Upload Artefact| S3Raw

    GitLab -->|CI/CD Push| ECR

    S3Proc -->|DBX Pipeline| DBX

    ECS -.->|Future Status Callback| TAF

    %% ========= Styling =========

    %% Storage
    classDef storage fill:#E3F2FD,stroke:#1E88E5,color:#0D47A1,stroke-width:1px;

    %% Compute / processing
    classDef compute fill:#E8F5E9,stroke:#43A047,color:#1B5E20,stroke-width:1px;

    %% External systems
    classDef external fill:#FFF3E0,stroke:#FB8C00,color:#E65100,stroke-width:1px;

    %% Apply classes
    class S3Raw,Glacier,S3Proc storage;
    class Lambda,ECS,ECR compute;
    class TAF,GitLab,DBX external;
```