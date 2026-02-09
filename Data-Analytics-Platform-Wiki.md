<html>
<body>
<!--StartFragment--><hr data-start="356" data-end="359">
<h1 data-start="361" data-end="393">Data Analytics Platform Wiki</h1>
<p data-start="394" data-end="469"><strong data-start="394" data-end="469">Databricks on AWS | Terraform | Databricks Asset Bundles | GitLab CI/CD</strong></p>
<hr data-start="471" data-end="474">
<h2 data-start="476" data-end="498">1. Purpose &amp; Vision</h2>
<p data-start="500" data-end="654">This Wiki documents the architecture, design decisions, and operating model for our <strong data-start="584" data-end="620">scalable data analytics platform</strong>, built on <strong data-start="631" data-end="653">Databricks and AWS</strong>.</p>
<h3 data-start="656" data-end="679">Platform Objectives</h3>
<ul data-start="680" data-end="898">
<li data-start="680" data-end="718">
<p data-start="682" data-end="718">Scalable from startup → growth stage</p>
</li>
<li data-start="719" data-end="748">
<p data-start="721" data-end="748">Fully reproducible from Git</p>
</li>
<li data-start="749" data-end="804">
<p data-start="751" data-end="804">Secure by default (least privilege, no manual access)</p>
</li>
<li data-start="805" data-end="842">
<p data-start="807" data-end="842">Strong CI/CD and testing discipline</p>
</li>
<li data-start="843" data-end="898">
<p data-start="845" data-end="898">Supports analytics, experimentation, and ML workloads</p>
</li>
</ul>
<p data-start="900" data-end="1006">This platform follows a <strong data-start="924" data-end="950">Lakehouse architecture</strong> and modern <strong data-start="962" data-end="994">Infrastructure-as-Code (IaC)</strong> principles.</p>
<hr data-start="1008" data-end="1011">
<h2 data-start="1013" data-end="1042">2. High-Level Architecture</h2>
<pre class="overflow-visible! px-0!" data-start="1044" data-end="1197"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>Data Sources
    ↓
AWS S3 (Bronze / Raw)
    ↓
Databricks (Spark + Delta Lake)
    ↓
AWS S3 (Silver / Gold)
    ↓
Analytics, Dashboards, ML, APIs
</span></span></code></div></div></pre>
<p data-start="1199" data-end="1211">Governed by:</p>
<ul data-start="1212" data-end="1356">
<li data-start="1212" data-end="1244">
<p data-start="1214" data-end="1244"><strong data-start="1214" data-end="1227">Terraform</strong> → Infrastructure</p>
</li>
<li data-start="1245" data-end="1310">
<p data-start="1247" data-end="1310"><strong data-start="1247" data-end="1281">Databricks Asset Bundles (DAB)</strong> → Jobs, workflows, notebooks</p>
</li>
<li data-start="1311" data-end="1356">
<p data-start="1313" data-end="1356"><strong data-start="1313" data-end="1329">GitLab CI/CD</strong> → Automation &amp; deployments</p>
</li>
</ul>
<hr data-start="1358" data-end="1361">
<h2 data-start="1363" data-end="1389">3. Environment Strategy</h2>
<p data-start="1391" data-end="1466">We maintain <strong data-start="1403" data-end="1428">separate environments</strong> to ensure safety and reproducibility.</p>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Environment | Purpose
-- | --
Dev | Fast iteration, experimentation
Staging | Pre-prod validation
Prod | Business-critical workloads

</div></div>
<hr data-start="2029" data-end="2032">
<h3 data-start="2034" data-end="2061">4.2 S3 Data Lake Layout</h3>
<p data-start="2063" data-end="2107">All data is stored in <strong data-start="2085" data-end="2106">Delta Lake format</strong>.</p>
<pre class="overflow-visible! px-0!" data-start="2109" data-end="2283"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>s3://datalake-{</span><span><span class="hljs-built_in">env</span></span><span>}/
├── bronze/
│   ├── source_a/
│   └── source_b/
├── silver/
│   ├── domain_x/
│   └── domain_y/
└── gold/
    ├── analytics/
    └── ml_features/
</span></span></code></div></div></pre>
<p data-start="2285" data-end="2300"><strong data-start="2285" data-end="2300">Data Layers</strong></p>
<ul data-start="2301" data-end="2418">
<li data-start="2301" data-end="2341">
<p data-start="2303" data-end="2341"><strong data-start="2303" data-end="2313">Bronze</strong>: Raw, append-only ingestion</p>
</li>
<li data-start="2342" data-end="2382">
<p data-start="2344" data-end="2382"><strong data-start="2344" data-end="2354">Silver</strong>: Cleaned, standardized data</p>
</li>
<li data-start="2383" data-end="2418">
<p data-start="2385" data-end="2418"><strong data-start="2385" data-end="2393">Gold</strong>: Business-ready datasets</p>
</li>
</ul>
<hr data-start="2420" data-end="2423">
<h2 data-start="2425" data-end="2457">5. Databricks Platform Design</h2>
<h3 data-start="2459" data-end="2477">5.1 Workspaces</h3>
<ul data-start="2479" data-end="2606">
<li data-start="2479" data-end="2521">
<p data-start="2481" data-end="2521">One Databricks workspace per environment</p>
</li>
<li data-start="2522" data-end="2568">
<p data-start="2524" data-end="2568">Connected to environment-specific S3 buckets</p>
</li>
<li data-start="2569" data-end="2606">
<p data-start="2571" data-end="2606">No shared state across environments</p>
</li>
</ul>
<hr data-start="2608" data-end="2611">
<h3 data-start="2613" data-end="2634">5.2 Unity Catalog</h3>
<p data-start="2636" data-end="2676">Unity Catalog is mandatory and used for:</p>
<ul data-start="2677" data-end="2746">
<li data-start="2677" data-end="2701">
<p data-start="2679" data-end="2701">Centralized governance</p>
</li>
<li data-start="2702" data-end="2718">
<p data-start="2704" data-end="2718">Access control</p>
</li>
<li data-start="2719" data-end="2729">
<p data-start="2721" data-end="2729">Auditing</p>
</li>
<li data-start="2730" data-end="2746">
<p data-start="2732" data-end="2746">Data discovery</p>
</li>
</ul>
<p data-start="2748" data-end="2769"><strong data-start="2748" data-end="2769">Structure Example</strong></p>
<pre class="overflow-visible! px-0!" data-start="2770" data-end="2834"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-attr">catalog:</span></span><span> </span><span><span class="hljs-string">analytics</span></span><span>
  </span><span><span class="hljs-attr">schema:</span></span><span> </span><span><span class="hljs-string">marketing</span></span><span>
  </span><span><span class="hljs-attr">schema:</span></span><span> </span><span><span class="hljs-string">finance</span></span><span>
</span></span></code></div></div></pre>
<p data-start="2836" data-end="2857">Access is granted at:</p>
<ul data-start="2858" data-end="2895">
<li data-start="2858" data-end="2867">
<p data-start="2860" data-end="2867">Catalog</p>
</li>
<li data-start="2868" data-end="2876">
<p data-start="2870" data-end="2876">Schema</p>
</li>
<li data-start="2877" data-end="2895">
<p data-start="2879" data-end="2895">Table/View level</p>
</li>
</ul>
<hr data-start="2897" data-end="2900">
<h2 data-start="2902" data-end="2942">6. Infrastructure as Code (Terraform)</h2>
<p data-start="2944" data-end="2996">Terraform manages <strong data-start="2962" data-end="2995">all long-lived infrastructure</strong>.</p>
<h3 data-start="2998" data-end="3025">6.1 What Terraform Owns</h3>
<p data-start="3027" data-end="3034"><strong data-start="3027" data-end="3034">AWS</strong></p>
<ul data-start="3035" data-end="3098">
<li data-start="3035" data-end="3047">
<p data-start="3037" data-end="3047">S3 buckets</p>
</li>
<li data-start="3048" data-end="3070">
<p data-start="3050" data-end="3070">IAM roles &amp; policies</p>
</li>
<li data-start="3071" data-end="3087">
<p data-start="3073" data-end="3087">VPC networking</p>
</li>
<li data-start="3088" data-end="3098">
<p data-start="3090" data-end="3098">KMS keys</p>
</li>
</ul>
<p data-start="3100" data-end="3114"><strong data-start="3100" data-end="3114">Databricks</strong></p>
<ul data-start="3115" data-end="3248">
<li data-start="3115" data-end="3127">
<p data-start="3117" data-end="3127">Workspaces</p>
</li>
<li data-start="3128" data-end="3153">
<p data-start="3130" data-end="3153">Unity Catalog metastore</p>
</li>
<li data-start="3154" data-end="3192">
<p data-start="3156" data-end="3192">External locations (S3 ↔ Databricks)</p>
</li>
<li data-start="3193" data-end="3211">
<p data-start="3195" data-end="3211">Cluster policies</p>
</li>
<li data-start="3212" data-end="3227">
<p data-start="3214" data-end="3227">Secret scopes</p>
</li>
<li data-start="3228" data-end="3248">
<p data-start="3230" data-end="3248">Service principals</p>
</li>
</ul>
<hr data-start="3250" data-end="3253">
<h3 data-start="3255" data-end="3293">6.2 Terraform Repository Structure</h3>
<pre class="overflow-visible! px-0!" data-start="3295" data-end="3463"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>infra/
├── modules/
│   ├── aws-datalake/
│   ├── databricks-workspace/
│   └── unity-catalog/
├── envs/
│   ├── dev/
│   ├── staging/
│   └── prod/
└── </span><span><span class="hljs-selector-tag">main</span></span><span><span class="hljs-selector-class">.tf</span></span><span>
</span></span></code></div></div></pre>
<p data-start="3465" data-end="3474"><strong data-start="3465" data-end="3474">Rules</strong></p>
<ul data-start="3475" data-end="3563">
<li data-start="3475" data-end="3509">
<p data-start="3477" data-end="3509">No manual infrastructure changes</p>
</li>
<li data-start="3510" data-end="3538">
<p data-start="3512" data-end="3538">All changes go through PRs</p>
</li>
<li data-start="3539" data-end="3563">
<p data-start="3541" data-end="3563">Applied only via CI/CD</p>
</li>
</ul>
<hr data-start="3565" data-end="3568">
<h2 data-start="3570" data-end="3606">7. Databricks Asset Bundles (DAB)</h2>
<p data-start="3608" data-end="3666">Databricks Asset Bundles define <strong data-start="3640" data-end="3665">all executable assets</strong>.</p>
<h3 data-start="3668" data-end="3694">7.1 What Goes Into DAB</h3>
<ul data-start="3696" data-end="3811">
<li data-start="3696" data-end="3714">
<p data-start="3698" data-end="3714">Jobs &amp; workflows</p>
</li>
<li data-start="3715" data-end="3726">
<p data-start="3717" data-end="3726">Notebooks</p>
</li>
<li data-start="3727" data-end="3748">
<p data-start="3729" data-end="3748">Python / Spark code</p>
</li>
<li data-start="3749" data-end="3761">
<p data-start="3751" data-end="3761">SQL assets</p>
</li>
<li data-start="3762" data-end="3774">
<p data-start="3764" data-end="3774">Scheduling</p>
</li>
<li data-start="3775" data-end="3811">
<p data-start="3777" data-end="3811">Environment-specific configuration</p>
</li>
</ul>
<p data-start="3813" data-end="3832"><strong data-start="3813" data-end="3832">Terraform ≠ DAB</strong></p>
<ul data-start="3833" data-end="3903">
<li data-start="3833" data-end="3872">
<p data-start="3835" data-end="3872">Terraform → platform &amp; infrastructure</p>
</li>
<li data-start="3873" data-end="3903">
<p data-start="3875" data-end="3903">DAB → data logic &amp; execution</p>
</li>
</ul>
<hr data-start="3905" data-end="3908">
<h3 data-start="3910" data-end="3939">7.2 DAB Project Structure</h3>
<pre class="overflow-visible! px-0!" data-start="3941" data-end="4105"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>analytics-platform/
├── databricks</span><span><span class="hljs-selector-class">.yml</span></span><span>
├── </span><span><span class="hljs-attribute">src</span></span><span>/
│   ├── ingestion/
│   ├── transformations/
│   └── features/
├── notebooks/
├── tests/
└── requirements</span><span><span class="hljs-selector-class">.txt</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="4107" data-end="4110">
<h3 data-start="4112" data-end="4145">7.3 DAB Configuration Pattern</h3>
<ul data-start="4147" data-end="4240">
<li data-start="4147" data-end="4189">
<p data-start="4149" data-end="4189">Same bundle deployed to all environments</p>
</li>
<li data-start="4190" data-end="4219">
<p data-start="4192" data-end="4219">Parameterized configuration</p>
</li>
<li data-start="4220" data-end="4240">
<p data-start="4222" data-end="4240">No secrets in YAML</p>
</li>
</ul>
<pre class="overflow-visible! px-0!" data-start="4242" data-end="4556"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-yaml"><span><span><span class="hljs-attr">bundle:</span></span><span>
  </span><span><span class="hljs-attr">name:</span></span><span> </span><span><span class="hljs-string">analytics-pipelines</span></span><span>

</span><span><span class="hljs-attr">targets:</span></span><span>
  </span><span><span class="hljs-attr">dev:</span></span><span>
    </span><span><span class="hljs-attr">workspace:</span></span><span>
      </span><span><span class="hljs-attr">host:</span></span><span> </span><span><span class="hljs-string">https://adb-dev...</span></span><span>
  </span><span><span class="hljs-attr">prod:</span></span><span>
    </span><span><span class="hljs-attr">workspace:</span></span><span>
      </span><span><span class="hljs-attr">host:</span></span><span> </span><span><span class="hljs-string">https://adb-prod...</span></span><span>

</span><span><span class="hljs-attr">resources:</span></span><span>
  </span><span><span class="hljs-attr">jobs:</span></span><span>
    </span><span><span class="hljs-attr">daily_pipeline:</span></span><span>
      </span><span><span class="hljs-attr">tasks:</span></span><span>
        </span><span><span class="hljs-bullet">-</span></span><span> </span><span><span class="hljs-attr">task_key:</span></span><span> </span><span><span class="hljs-string">ingest</span></span><span>
          </span><span><span class="hljs-attr">notebook_task:</span></span><span>
            </span><span><span class="hljs-attr">notebook_path:</span></span><span> </span><span><span class="hljs-string">notebooks/ingest</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="4558" data-end="4561">
<h2 data-start="4563" data-end="4586">8. CI/CD with GitLab</h2>
<p data-start="4588" data-end="4631">CI/CD is the <strong data-start="4601" data-end="4630">only deployment mechanism</strong>.</p>
<hr data-start="4633" data-end="4636">
<h3 data-start="4638" data-end="4671">8.1 Pipeline Responsibilities</h3>
<p data-start="4673" data-end="4693"><strong data-start="4673" data-end="4693">Data Pipeline CI</strong></p>
<ol data-start="4694" data-end="4804">
<li data-start="4694" data-end="4714">
<p data-start="4697" data-end="4714">Lint &amp; unit tests</p>
</li>
<li data-start="4715" data-end="4740">
<p data-start="4718" data-end="4740">Build Python artifacts</p>
</li>
<li data-start="4741" data-end="4772">
<p data-start="4744" data-end="4772"><code data-start="4744" data-end="4772">databricks bundle validate</code></p>
</li>
<li data-start="4773" data-end="4789">
<p data-start="4776" data-end="4789">Deploy bundle</p>
</li>
<li data-start="4790" data-end="4804">
<p data-start="4793" data-end="4804">Smoke tests</p>
</li>
</ol>
<p data-start="4806" data-end="4827"><strong data-start="4806" data-end="4827">Infrastructure CI</strong></p>
<ol data-start="4828" data-end="4898">
<li data-start="4828" data-end="4845">
<p data-start="4831" data-end="4845">Terraform plan</p>
</li>
<li data-start="4846" data-end="4879">
<p data-start="4849" data-end="4879">Manual approval (staging/prod)</p>
</li>
<li data-start="4880" data-end="4898">
<p data-start="4883" data-end="4898">Terraform apply</p>
</li>
</ol>
<hr data-start="4900" data-end="4903">
<h3 data-start="4905" data-end="4931">8.2 Branching Strategy</h3>
<pre class="overflow-visible! px-0!" data-start="4933" data-end="5033"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>feature/* → merge request
   ↓
develop → </span><span><span class="hljs-keyword">auto</span></span><span> deploy </span><span><span class="hljs-keyword">to</span></span><span> dev
   ↓
main → gated deploy </span><span><span class="hljs-keyword">to</span></span><span> prod
</span></span></code></div></div></pre>
<hr data-start="5035" data-end="5038">
<h3 data-start="5040" data-end="5064">8.3 Deployment Rules</h3>
<ul data-start="5066" data-end="5148">
<li data-start="5066" data-end="5082">
<p data-start="5068" data-end="5082">Dev: automatic</p>
</li>
<li data-start="5083" data-end="5111">
<p data-start="5085" data-end="5111">Staging: approval required</p>
</li>
<li data-start="5112" data-end="5148">
<p data-start="5114" data-end="5148">Prod: approval + restricted access</p>
</li>
</ul>
<hr data-start="5150" data-end="5153">
<h2 data-start="5155" data-end="5175">9. Security Model</h2>
<h3 data-start="5177" data-end="5191">Databricks</h3>
<ul data-start="5192" data-end="5314">
<li data-start="5192" data-end="5234">
<p data-start="5194" data-end="5234">Service principals only (no user tokens)</p>
</li>
<li data-start="5235" data-end="5269">
<p data-start="5237" data-end="5269">Unity Catalog for access control</p>
</li>
<li data-start="5270" data-end="5314">
<p data-start="5272" data-end="5314">Secrets stored in Databricks secret scopes</p>
</li>
</ul>
<h3 data-start="5316" data-end="5323">AWS</h3>
<ul data-start="5324" data-end="5422">
<li data-start="5324" data-end="5356">
<p data-start="5326" data-end="5356">IAM roles with least privilege</p>
</li>
<li data-start="5357" data-end="5380">
<p data-start="5359" data-end="5380">No static access keys</p>
</li>
<li data-start="5381" data-end="5422">
<p data-start="5383" data-end="5422">CI/CD uses workload identity federation</p>
</li>
</ul>
<hr data-start="5424" data-end="5427">
<h2 data-start="5429" data-end="5463">10. Observability &amp; Reliability</h2>
<h3 data-start="5465" data-end="5479">Monitoring</h3>
<ul data-start="5480" data-end="5551">
<li data-start="5480" data-end="5504">
<p data-start="5482" data-end="5504">Databricks job metrics</p>
</li>
<li data-start="5505" data-end="5522">
<p data-start="5507" data-end="5522">CloudWatch logs</p>
</li>
<li data-start="5523" data-end="5551">
<p data-start="5525" data-end="5551">Pipeline execution history</p>
</li>
</ul>
<h3 data-start="5553" data-end="5569">Data Quality</h3>
<ul data-start="5570" data-end="5627">
<li data-start="5570" data-end="5588">
<p data-start="5572" data-end="5588">Row count checks</p>
</li>
<li data-start="5589" data-end="5607">
<p data-start="5591" data-end="5607">Freshness checks</p>
</li>
<li data-start="5608" data-end="5627">
<p data-start="5610" data-end="5627">Schema validation</p>
</li>
</ul>
<h3 data-start="5629" data-end="5649">Failure Handling</h3>
<ul data-start="5650" data-end="5720">
<li data-start="5650" data-end="5666">
<p data-start="5652" data-end="5666">Retry policies</p>
</li>
<li data-start="5667" data-end="5697">
<p data-start="5669" data-end="5697">Alerting (Slack / PagerDuty)</p>
</li>
<li data-start="5698" data-end="5720">
<p data-start="5700" data-end="5720">Idempotent pipelines</p>
</li>
</ul>
<hr data-start="5722" data-end="5725">
<h2 data-start="5727" data-end="5754">11. Operating Principles</h2>
<ul data-start="5756" data-end="5907">
<li data-start="5756" data-end="5787">
<p data-start="5758" data-end="5787">Everything is defined as code</p>
</li>
<li data-start="5788" data-end="5812">
<p data-start="5790" data-end="5812">No manual prod changes</p>
</li>
<li data-start="5813" data-end="5849">
<p data-start="5815" data-end="5849">Same code runs in all environments</p>
</li>
<li data-start="5850" data-end="5876">
<p data-start="5852" data-end="5876">Security is not optional</p>
</li>
<li data-start="5877" data-end="5907">
<p data-start="5879" data-end="5907">CI/CD is the source of truth</p>
</li>
</ul>
<hr data-start="5909" data-end="5912">
<h2 data-start="5914" data-end="5938">12. Future Extensions</h2>
<p data-start="5940" data-end="5967">This architecture supports:</p>
<ul data-start="5968" data-end="6072">
<li data-start="5968" data-end="5997">
<p data-start="5970" data-end="5997">Streaming (Kafka / Kinesis)</p>
</li>
<li data-start="5998" data-end="6014">
<p data-start="6000" data-end="6014">Feature stores</p>
</li>
<li data-start="6015" data-end="6033">
<p data-start="6017" data-end="6033">Online inference</p>
</li>
<li data-start="6034" data-end="6048">
<p data-start="6036" data-end="6048">Data sharing</p>
</li>
<li data-start="6049" data-end="6072">
<p data-start="6051" data-end="6072">Advanced ML workflows</p>
</li>
</ul>
<hr data-start="6074" data-end="6077">
<h2 data-start="6079" data-end="6111">13. Ownership &amp; Contributions</h2>
<ul data-start="6113" data-end="6221">
<li data-start="6113" data-end="6156">
<p data-start="6115" data-end="6156">Platform team owns infrastructure &amp; CI/CD</p>
</li>
<li data-start="6157" data-end="6190">
<p data-start="6159" data-end="6190">Domain teams own data pipelines</p>
</li>
<li data-start="6191" data-end="6221">
<p data-start="6193" data-end="6221">All changes reviewed via PRs</p>
</li>
</ul>
<hr data-start="6223" data-end="6226">
<h3 data-start="6228" data-end="6239">✅ TL;DR</h3>
<p data-start="6240" data-end="6319">This Wiki defines a <strong data-start="6260" data-end="6318">production-grade, startup-friendly Databricks platform</strong>:</p>
<ul data-start="6320" data-end="6443">
<li data-start="6320" data-end="6335">
<p data-start="6322" data-end="6335">AWS for scale</p>
</li>
<li data-start="6336" data-end="6367">
<p data-start="6338" data-end="6367">Databricks for analytics &amp; ML</p>
</li>
<li data-start="6368" data-end="6393">
<p data-start="6370" data-end="6393">Terraform for stability</p>
</li>
<li data-start="6394" data-end="6415">
<p data-start="6396" data-end="6415">DAB for consistency</p>
</li>
<li data-start="6416" data-end="6443">
<p data-start="6418" data-end="6443">GitLab CI/CD for velocity</p></li></ul><!--EndFragment-->
</body>
</html>