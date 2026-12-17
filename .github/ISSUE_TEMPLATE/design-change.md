name: 设计或契约变更
about: 改已拍板条款、放宽白名单、破坏性契约变更，先报用户批准
title: "[设计变更] "
labels: []
body:
  - type: textarea
    id: current
    attributes:
      label: 现行条款
      description: 条款编号与原文
    validations:
      required: true
  - type: textarea
    id: change
    attributes:
      label: 拟改为
    validations:
      required: true
  - type: textarea
    id: reason
    attributes:
      label: 理由与影响面
      description: 涉及的代码仓、契约、在途批次
    validations:
      required: true
  - type: textarea
    id: approval
    attributes:
      label: 用户批准记录
      description: 日期与原话要点；未批准前不得开工
