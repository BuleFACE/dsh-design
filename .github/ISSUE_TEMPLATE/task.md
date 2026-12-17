name: 任务 issue
about: 一个 issue 不超过 0.5 人日，文件所有权互斥，依赖成 DAG
title: "[B<批次>-I<序号>] "
labels: []
body:
  - type: input
    id: goal
    attributes:
      label: 目标
      description: 做完后可观察到的结果，一句话
    validations:
      required: true
  - type: textarea
    id: files
    attributes:
      label: 文件所有权
      description: 本 issue 独占的文件或目录；与他人重叠即不合法
    validations:
      required: true
  - type: textarea
    id: deps
    attributes:
      label: 依赖
      description: 前置 issue 编号；无则写"无"
    validations:
      required: true
  - type: textarea
    id: acceptance
    attributes:
      label: 验收
      description: 可复现的检查命令与预期结果
    validations:
      required: true
  - type: textarea
    id: design
    attributes:
      label: 设计依据
      description: dsh-design 中的基线条款号或契约条目
