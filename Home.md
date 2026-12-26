Welcome to the PCIe-CXL wiki!

# Objective
To enhance popular open-source AI tools—like run:ai, Parallax, vLLM, SGLang, AirLLM, DisTrO, Ollama, llm-d, and Petals to natively support AI workloads that run on PCIe-CXL attached AI accelerator cards, enabling both inference, fine-tuning of large models and training scenarios allowing users to build their own AI accelerator hardware-agnostic AI Platforms.
Democratizing access to large language models, proving that accessible, high-performance LLM inference is achievable beyond centralized data centers and on the hardware, people already own. Thus, making Software-Defined AI Factories (SDAF) ubiquitous for inference and running Agentic AI workflows, Edge and telecom backhaul system use cases.


## Problem Statement
Today’s AI hardware accelerators ecosystem is fragmented, yet most all-in-one software suites support only a narrow slice of it. Support for CPUs, GPUs, NPUs, ASICs, FPGAs, Neuromorphic and Photonic AI accelerators from various suppliers is typically limited or missing entirely.

## Proposed Solution
This open-source software helps organizations fine-tune, deploy, and optimize large language, multimodal models (LLM, LMM) inference and Agentic AI workloads with greater efficiency and lower total cost of ownership (TCO).

By running on heterogeneous, PCIe-based AI accelerators, it supports both inference and training on-premises and at the edge, reducing total cost of ownership while improving return on investment and ensures full control over data to deliver a straightforward platform with predictable, transparent, and controllable economics (tokenomics).

## Value Proposition
* Hardware-agnostic compatibility: Leverages rapid communication via PCIe-CXL to improve performance across various AI card platforms. 
* Open ecosystem enhancement: Enriches popular ML tools, Multi-modal LLMs to support cutting-edge AI accelerator integration, benefiting the broader community.
* Empowers users to build their own AI accelerator hardware-agnostic AI Platforms.

## Implementation Plan
* Identify candidate tools (e.g., run:ai, drivers, MPI-based frameworks) for PCIe-CXL integration. 
* Design new modules or adapters that bridge existing workflows to PCIe-CXL accelerator APIs. 
* Prototype with representative workloads (inference and training). Test performance and compatibility across different accelerator cards. 
* Document integration steps and best practices for end users with monitoring and Observability features.
* Documentation to support transparency and accountability.

## Budget Estimates
Typical resource breakdowns will include: 
* Development hours for adapter design and coding 
* Testing infrastructure (access to various PCIe-CXL accelerator hardware) 
* Documentation and community support time

## Risks and Mitigation
* Hardware diversity: PCIe-CXL AI cards differ in interface and requirements. 
* Mitigation: Start with a few mainstream accelerator models. 
* Complex integrations: Code modifications may introduce instability. 
* Mitigation: Employ rigorous testing and modular architecture. 
* Project scope creep: Too many tool integrations could dilute focus. 
* Mitigation: Prioritize integration targets based on impact and feasibility.
* NIST AI Risk Management, and TRiSM Framework.

## Success Metrics
* Number of AI frameworks successfully extended for PCIe-CXL. 
* Performance gains in inference/training benchmarks. 
* Adoption by open-source communities (stars, forks, contributions). 
* Positive feedback from early adopters.

## Next Steps
* Define supported PCIe-CXL accelerator platforms and target AI frameworks. 
* Create a development roadmap and prioritize integration effort. 
* Develop initial proof-of-concept adapter for one combination (e.g., run:ai + a specific card). Build out benchmarking suite for performance validation. 
* Expand documentation and encourage community contributions.

## Appendices
* Languages used: Python, C/C++, Rust and others
* Related topics/tags: cuda, k8s, k3s, mpi4py, runai, cxl, onnxoptimizer, vllm, opentelemetry-ebpf-profiler, mpio, DisTrO, cxl-mem, photonics-computing, ollama, llm-d, paxos-cluster, onnxoptimizer, Triton, TensorRT, Petals, Parallax, SGLang, ray and others 
* External reference: Links to Medium article comparing AI/ML hardware performance and DIY AI Hardware 
1. https://medium.com/@maneeshsharma_68969/comparing-performance-of-ai-ml-hardware-a0d18cf657a0 
2. https://medium.com/@maneeshsharma_68969/diy-ai-infrastructure-a7a1ecf8d688
3. https://gradient.network/parallax.pdf
4. https://arxiv.org/abs/2209.01188
5. https://arxiv.org/abs/2509.26182
6. https://arxiv.org/abs/2309.06180
7. https://arxiv.org/abs/1706.01160
8. https://docs.nvidia.com/deeplearning/triton-inference-server/user-guide/docs/index.html
9. https://www.jeffgeerling.com/blog/2025/all-intel-gpus-run-on-raspberry-pi-and-risc-v
10. https://developer.nvidia.com/dcgm
11. https://docs.ray.io/en/latest/cluster/getting-started.html
12. https://github.com/NVIDIA/TensorRT
13. https://catalog.ngc.nvidia.com/
14. https://www.amd.com/content/dam/amd/en/documents/pensando-technical-docs/product-briefs/pollara-product-brief.pdf
15. https://www.gigabyte.com/PC-Accessory/AI-TOP-CXL-R5X4
16. https://csrc.nist.gov/projects/post-quantum-cryptography
17. https://falcon-sign.info/falcon.pdf
18. https://cdi.liqid.com/hubfs/Liqid-CXL%20HBA-102725.pdf
19. https://cdi.liqid.com/hubfs/Liqid-CXL%202.0%20Fabric_072125.pdf
20. https://www.broadcom.com/products/ethernet-connectivity/network-adapters/n1800go
21. https://arxiv.org/pdf/2511.15950
22. https://www.qualcomm.com/news/releases/2025/10/qualcomm-unveils-ai200-and-ai250-redefining-rack-scale-data-cent
23. https://www.mobilint.com/aries/mla100
24. https://www.qualcomm.com/internet-of-things/solutions/ai-on-prem-appliance
25. https://www.qualcomm.com/developer/software/qualcomm-ai-inference-suite
26. https://www.qualcomm.com/content/dam/qcomm-martech/dm-assets/documents/Prod_Brief_QCOM_Cloud_AI_100_Ultra.pdf
27. https://store.axelera.ai/products/metis-pcie-card-unmatched-performance-for-edge-ai-applications
28. https://www.gigabyte.com/Motherboard/TRX50-AERO-D-rev-12
29. https://github.com/exo-explore/exo
30. https://arxiv.org/pdf/2503.01861v3
31. https://huggingface.co/blog/ibm-research/cuga-on-hugging-face
32. https://huggingface.co/collections/nvidia/nvidia-nemotron-v3
33. https://mikrotik.com/product/ccr2004_1g_2xs_pcie
34. https://www.asus.com/networking-iot-servers/wired-networking/all-series/xg-c100c/
35. https://www.tp-link.com/in/home-networking/pci-adapter/tx401/
36. https://github.com/ml-explore/mlx
37. https://aaif.io/
38. https://www.kolosal.ai/
39. https://www.foundrylocal.ai/models
40. https://plugable.com/blogs/news/plugable-introduces-tbt5-ai-at-ces-secure-local-ai-powered-by-thunderbolt-5
41. https://market.cephalon.ai/aigc
42. https://www.marvell.com/blogs/5x-more-queries-per-second-cxl-compute-accelerators-for-ai.html
43. https://www.opencompute.org/products/45/nvidia-mellanox-connectx-6-dx-dual-port-100gbe-ocp30
44. https://www.opencompute.org/ai-marketplace/products/528/nvidia-connectx-7-nic-single-port-400gbs-ocp-30
45. https://openclaw.ai/
46. https://github.com/Gen-Verse/OpenClaw-RL
47. https://picoclaw.ai/
48. https://github.com/NemoClaw/
49. https://hydrahost.com/
50. https://canonical.com/maas
51. https://docs.openstack.org/ironic/latest/
52. https://www.asus.com/motherboards-components/motherboards/workstation/pro-ws-wrx90e-sage-se/
53. https://github.com/NVIDIA/NemoClaw
54. https://docs.nvidia.com/nemoclaw/latest/
55. https://pypi.org/project/llama-benchy/
56. https://github.com/eugr/llama-benchy
57. https://docs.tinygrad.org/tinygpu/
58. https://github.com/agentskills/agentskills
59. https://github.com/NVIDIA/DCGM
60. https://github.com/NVIDIA/gpu-usage-monitor
61. https://www.amd.com/en/products/processors/desktops/ryzen/ryzen-ai-halo.html
62. https://nvidia.github.io/daqiri/
63. https://github.com/NVIDIA/SkillSpector
64. https://www.sglang.io/
65. https://hermes-agent.nousresearch.com/
66. https://github.com/JustVugg/colibri
67. https://jwpm.com.au/industrial-marketing-blog/the-neuromorphic-wedge-custom-akida-fabric-board-concept
68. https://www.vmware.com/products/app-platform/tanzu
69. https://www.vmware.com/products/app-platform/tanzu-data-intelligence
70. https://www.vmware.com/products/app-platform/tanzu-spring
71. https://www.intel.com/content/www/us/en/products/details/processors/ai-accelerators/gaudi.html
72. https://www.intel.com/content/www/us/en/content-details/833842/intel-gaudi-3-ai-accelerator-32-node-cluster-reference-design-white-paper.html
73. https://arxiv.org/abs/2603.28052
74. https://arxiv.org/abs/2607.20709
75. https://arxiv.org/abs/2605.27922
76. https://docs.nvidia.com/sync/latest/index.html
77. https://www.jetson-ai-lab.com/tutorials/live-vlm-webui/
78. https://developer.brainchip.com/symphony-community-akida-bundle/
79. https://github.com/cuga-project
80. https://www.ibm.com/docs/en/sovereign-core/1.1.0?topic=service-ai-agent-types
81. https://superlinked.com/
82. https://www.nvidia.com/en-us/ai/dynamo/
83. https://ualinkconsortium.org/
84. https://sparkrun.dev/
85. https://community.ibm.com/community/user/blogs/christopher-maestas/2026/05/30/cas-for-scale-system-6000
86. https://github.com/PlatformLab/Homa
87. https://www.huawei.com/en/news/2026/9/hc-lingqu-agent-ai
88. https://developer.nvidia.com/networking/doca
89. https://www.nvidia.com/en-us/networking/products/data-processing-unit/
90. https://developer.nvidia.com/blog/benchmarking-llm-inference-at-scale-with-aiperf/
91. https://arxiv.org/abs/2504.17577
92. https://tilelang.com/
93. https://github.com/EdgeSDMF/Deviant-AI-Rig
94. https://learn.microsoft.com/en-us/windows-server/remote/remote-desktop-services/overview
95. https://www.parallels.com/
96. https://github.com/lyogavin/airllm
97. https://github.com/NousResearch/DisTrO
98. https://github.com/llm-d/llm-d
99. https://www.ti.com/lit/an/snaa386/snaa386.pdf?ts=1791742010672&ref_url=https%253A%252F%252Fwww.youtube.com%252F
100. https://www.innodisk.com/en/products/dram-modules/cxl/cxl-add-in-card
101. https://investor.marvell.com/news-events/press-releases/detail/1037/adding-and-replacing-marvell-unveils-second-generation-structera-x-industry-first-six-channel-cxl-3-2-memory-expanders-for-ai-inference
102. https://tmog.org/
103. https://www.amd.com/en/solutions/data-center/networking.html
104. https://www.amd.com/en/products/network-interface-cards/pensando.html
105. https://docs.nvidia.com/run-ai/self-hosted/documentation/home
106. https://github.com/dsx-ai-factory/run-ai
107. https://github.com/modelscope/ms-swift
108. https://research.ibm.com/publications/materials-design-of-phase-change-memory-for-analog-in-memory-computing-applications
109. https://slurm.schedmd.com/overview.html
110. https://servers.asus.com/products/servers/gpu-servers/XA-P2N-E2
111. https://www.supermicro.com/en/products/motherboard/h13svw-nt
112. https://www.asrockrack.com/minisite/EPYC8005/
113. https://www.hpe.com/in/en/amd-epyc-processors-powering-hpe-proliant-servers.html
114. https://www.nvidia.com/en-us/solutions/ai/agent-safety/
115. https://www.amd.com/en/blogs/2026/advancing-vran-economics-with-amd-epyctm-8005-server-cpus.html
116. https://www.nvidia.com/en-in/networking/products/infiniband/quantum-x800/
117. https://www.gigabyte.com/in/Enterprise/GPU-Server/G494-ZB4-AAP2
118. https://nvidianews.nvidia.com/news/nvidia-nokia-and-leading-telecom-operators-turn-networks-into-distributed-intelligence-platforms
119. https://www.msi.com/Landing/NVIDIA-DGX-STATION
120. https://github.com/geerlingguy/beowulf-ai-cluster
121. https://github.com/ggml-org/llama.cpp
122. https://llama.app/
123. https://metaflow.org/
124. https://www.nvidia.com/en-in/autonomous-machines/embedded-systems/jetson-thor/
125. https://mikrotik.com/
126. https://max.modular.com/
127. https://mlcommons.org/benchmarks/client/
128. https://developer.nvidia.com/topics/ai/nemotron
129. https://www.nvidia.com/en-us/ai-data-science/products/nemo/
130. https://arxiv.org/abs/2601.07055
131. https://github.com/facebookresearch/drzero
132. https://wici.ai/article/running-800b-models-with-inferssd
133. https://research.google/blog/turboquant-redefining-ai-efficiency-with-extreme-compression/
134. https://www.nvidia.com/en-in/data-center/lpx/
135. https://lmstudio.ai/
136. https://comfy.org/
137. https://www.jan.ai/
138. https://ollama.com/
139. https://openai.com/index/introducing-gpt-6-cyber/
140. https://developer.nvidia.com/blog/manage-kubernetes-clusters-for-gpu-infrastructure-with-nvidia-kubernetes-engine/
141. https://blog.google/innovation-and-ai/infrastructure-and-cloud/global-network/tpu-8i-max-and-8tx/
142. https://www.asteralabs.com/products/leo-smart-memory-controllers/
143. https://www.penguinsolutions.com/en-us/resources/tours/memoryai-kv-cache-server
144. https://www.penguinsolutions.com/en-us/products/smart-modular-cxl-based-solutions
145. https://github.com/Niko1221/Strata
146. https://www.hp.com/us-en/solutions/remote-system-controller.html
147. https://www.lucebox.com/
148. https://github.com/GGZ14/vllm-mxfp4
149. https://github.com/openwrt/rtl8127
<img width="1096" height="355" alt="image" src="https://github.com/user-attachments/assets/ad759520-4ec0-4405-a69f-4f1ef7830eb3" />
<img width="1002" height="557" alt="image" src="https://github.com/user-attachments/assets/5c5c9719-51db-4d3a-bbdb-ef0ba7a9e91a" />
<img width="1172" height="647" alt="image" src="https://github.com/user-attachments/assets/bbbad8bb-84c1-4e92-9f0b-9c573af95dd7" />
