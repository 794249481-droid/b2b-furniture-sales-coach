# B2B Furniture Sales Coach

> A reusable sales-coaching Skill for furniture and other specification-heavy B2B products.

一个可迁移的销售教练 Skill：把产品知识、客户需求确认、报价边界、异议处理和售后流程组织成可复用的 AI 工作流。它不包含任何公司名称、真实价格或客户记录。

## What it does

- asks a consistent discovery sequence before recommending products
- separates verified facts, assumptions and items requiring confirmation
- produces concise reply drafts in Chinese or English
- guides quotation, order handoff and after-sales escalation
- keeps a reusable FAQ and policy checklist

## Install / use

Copy `SKILL.md` and the `knowledge/` folder into your agent's skill directory, or paste the workflow into your preferred AI tool. Start with the prompt in `examples/demo.md`.

## Design principles

1. Never invent a specification, lead time, warranty or price.
2. Ask for missing dimensions, quantity, destination and delivery terms.
3. Mark company-specific policy as `NEEDS_CONFIRMATION`.
4. Keep customer data out of public examples.

## License

MIT. See [LICENSE](LICENSE).

