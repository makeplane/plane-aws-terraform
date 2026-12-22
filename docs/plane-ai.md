# Plane AI

> **Not available in this version of the module.** It refuses `enable_components.pi` at plan, because Plane v4.2.1 and
> earlier don't support it on Amazon OpenSearch Service (only release tags are checked). This page describes the setup.

Off by default. `enable_components = { pi = true }` turns it on, and the module then sets up everything it needs: its
database, a chat model and semantic search. Plane AI reads its models from its environment, which the module sets;
there is nothing to configure in the admin UI. It needs OpenSearch (on by default): at its first start, Plane AI
creates the embedding model in OpenSearch (an ML connector to the provider), its pipelines and its indexes.

**API keys (default, `pi.provider = "api_keys"`).** One chat key and embeddings on Cohere
(`api_keys.embedding_model`, default `cohere/embed-v4.0`). `api_keys.chat_provider` says what the chat key is for:

| `chat_provider` | Chat key | What Plane AI offers |
|---|---|---|
| `openai` (default), `anthropic`, `xai`, `baseten`, `meta` | That vendor's API key | The vendor's built-in models in the model picker; Plane AI picks the default and runs its background calls on cheaper models of the same vendor. Web search works with `openai`, `anthropic`, `xai` and `meta`, not `baseten`. Nothing else to set |
| `custom` | The key of your own endpoint | Your own model on any OpenAI-compatible API (pi's custom LLM): exactly one model, for every chat and background call, no web search. Set `api_keys.chat_base_url` and `api_keys.chat_model` (the model ID that API expects), optionally `chat_model_name` (shown in Plane AI) and `chat_max_tokens` (its context window, default 128000) |

A vendor key is simpler and gives more models and features; `custom` is for a model the vendors don't cover, such as
Azure OpenAI, vLLM, Ollama, LiteLLM or OpenRouter. `chat_base_url`, `chat_model`, `chat_model_name` and
`chat_max_tokens` are only for `custom`: the module refuses them with a vendor.

`custom` requires an OpenAI-compatible API: Plane AI calls the OpenAI Chat Completions API at `chat_base_url` (for
example `https://my-llm.example.com/v1`, serving `/chat/completions`) with the key as a bearer token. Other APIs, such
as Anthropic's native API or Bedrock's runtime API, don't work with `custom`: use the vendor value, or a gateway such
as LiteLLM that exposes an OpenAI-compatible endpoint. With OpenAI's newer model IDs (GPT-5.6 and later) Plane AI
calls the Responses API, so the endpoint must also serve `/responses`; for OpenAI itself, prefer
`chat_provider = "openai"`.

The model behind `custom` must support tool calling and structured output (JSON schema) on the OpenAI Chat Completions
API. Plane AI is only as good as the model: a small model may miss answers about your workspace. `chat_max_tokens` is
the model's context window as Plane AI sees it; it isn't sent to the endpoint as a limit on answers. Plane AI uses one
chat provider at a time: a vendor key and a custom model aren't combined, so no Plane AI call goes to a provider you
didn't choose.

Both keys are required: the module refuses Plane AI without them. Store them in Secrets Manager, in the same account
and region (encrypted with `aws/secretsmanager` or this module's KMS key), and pass the full ARNs. Store the Cohere key
as a JSON field, named by `embedding_key_json_field` (required): Amazon OpenSearch Service reads it from the secret
itself. The chat key can be a plain-text secret, or a JSON field named by `chat_key_json_field`; one JSON secret can
hold both:

```bash
aws secretsmanager create-secret --name plane/ai-keys \
  --secret-string '{"chat_key":"<OpenAI API key>","cohere_key":"<Cohere key>"}'
```

```hcl
pi = {
  api_keys = {
    # chat_provider defaults to "openai"
    chat_key_secret_arn      = "arn:aws:secretsmanager:<region>:<account>:secret:plane/ai-keys-AbCdEf"
    chat_key_json_field      = "chat_key"
    embedding_key_secret_arn = "arn:aws:secretsmanager:<region>:<account>:secret:plane/ai-keys-AbCdEf"
    embedding_key_json_field = "cohere_key"
  }
}
```

Your own model instead (`custom`):

```hcl
pi = {
  api_keys = {
    chat_provider            = "custom"
    chat_base_url            = "https://my-llm.example.com/v1" # OpenAI Chat Completions API
    chat_model               = "gpt-oss-120b"
    chat_key_secret_arn      = "arn:aws:secretsmanager:<region>:<account>:secret:plane/ai-keys-AbCdEf"
    chat_key_json_field      = "chat_key"
    embedding_key_secret_arn = "arn:aws:secretsmanager:<region>:<account>:secret:plane/ai-keys-AbCdEf"
    embedding_key_json_field = "cohere_key"
  }
}
```

External Secrets copies them into the `plane-ai-providers` Secret, which the chart mounts on every Plane AI pod; the
chat key lands in the variable Plane AI reads for that provider (`OPENAI_API_KEY`, `CLAUDE_API_KEY`, `XAI_API_KEY`,
`BASETEN_API_KEY`, `META_API_KEY`, or `CUSTOM_LLM_API_KEY` for `custom`), the embedding key in `COHERE_API_KEY`. The
keys never pass through Terraform or Helm values.

Amazon OpenSearch Service doesn't accept a raw key in an ML connector: the connector names the secret and a role that
may read it, and the service reads the key itself. The module creates that role (`<name>-pi-embeddings`): only the
module's domain can assume it, and it may read only the embedding key's secret (`secretsmanager:GetSecretValue`, and
`kms:Decrypt` with this module's KMS key through Secrets Manager). Plane AI gets the role, the secret's ARN and the
field (`AWS_OPENSEARCH_CONNECTOR_ROLE_ARN`, `AWS_OPENSEARCH_CONNECTOR_SECRET_ARN`, `AWS_OPENSEARCH_CONNECTOR_SECRET_KEY`),
and its migrator assumes the role once to create the connector.

**Moving the Cohere key to another secret.** Amazon OpenSearch Service reads the key from the secret named in the
connector Plane AI created, and Plane AI doesn't update that connector. After you change
`pi.api_keys.embedding_key_secret_arn` (or `embedding_key_json_field`) and apply, re-point it, then restart Plane AI
(`pier.cli opensearch` needs Plane v4.1.0 or later, which key mode requires anyway):

```bash
kubectl -n plane exec deploy/plane-pi-api-wl -- python -m pier.cli opensearch model --force --yes
kubectl -n plane rollout restart deploy/plane-pi-api-wl deploy/plane-pi-worker-wl deploy/plane-pi-beat-wl
```

Until then, new data isn't embedded and search by meaning fails. The replaced connector and model stay in OpenSearch,
undeployed. Rotating the key's value in the same secret needs nothing.

**Amazon Bedrock (alternative, `pi.provider = "bedrock"`): no keys.**

| What | Default | Set with |
|---|---|---|
| Embeddings | Amazon Titan Text Embeddings V2, in this region | `pi.bedrock.embedding_model`: `bedrock/amazon.titan-embed-text-v2`, `bedrock/amazon.titan-embed-text-v1`, `bedrock/cohere.embed-english-v3` or `bedrock/cohere.embed-multilingual-v3` |
| Chat | Claude Sonnet 4.6 through global cross-Region inference (`global.anthropic.claude-sonnet-4-6`) | `pi.bedrock.chat_model_id`: an Anthropic Claude cross-Region inference profile ID, `global.` or a geography prefix (`us.`, `us-gov.`, `eu.`, `apac.`, `jp.`, `au.`, `ca.`, `in.`) to keep requests in that geography; a bare `anthropic.claude-*` ID is rejected (current Claude models aren't served on demand in one region), plus `chat_model_name` and `chat_max_tokens` (the model's output limit) |

The module creates an application inference profile for each model (`<name>-pi-embeddings`, `<name>-pi-chat`, with
your tags, for cost allocation). Plane's Pod Identity role may read and invoke the chat profile, and only through it
the cross-Region profile it copies and its model. OpenSearch calls the embeddings profile with a role the module creates for it (`<name>-pi-embeddings`): only the
module's domain can assume it, and it may invoke only that profile. Plane AI's migrator assumes the same role once to
create the connector. The domain has no fine-grained access control, so IAM alone authorizes this.

Before you turn it on:

- **The models must be available in your region.** Titan Text Embeddings V2 runs in the region; the default chat model
  uses global cross-Region inference from the region. Check
  [Supported Regions and models for inference profiles](https://docs.aws.amazon.com/bedrock/latest/userguide/inference-profiles-support.html).
  Global inference processes requests in any supported commercial region; use a geographic profile ID if that doesn't
  fit your data residency rules. An SCP that blocks regions must allow `aws:RequestedRegion = "unspecified"` for it.
- **Model access, once per account.** Bedrock enables serverless models by default, but Anthropic models need the
  first-time use case form (Bedrock console, any Anthropic model) and are sold through AWS Marketplace: the first call
  in the account must come from someone allowed `aws-marketplace:Subscribe` (Plane's role isn't). Open the chat model
  once in the Bedrock playground as an administrator before installing. Amazon Titan needs neither. See
  [model access](https://docs.aws.amazon.com/bedrock/latest/userguide/model-access.html).
- **Costs:** Bedrock bills per token: embeddings for every work item, page and search Plane AI indexes or runs, chat for
  every message; see [Amazon Bedrock pricing](https://aws.amazon.com/bedrock/pricing/). The OpenSearch domain doesn't
  change: the models are remote, so no ML nodes.

**Choose the embedding model before the first install**, even if you turn Plane AI on later. Plane's own search
indexes (work items, pages) are created at the first install with the vector dimension of the embedding model `pi`
selects (`pi.provider`, then `api_keys.embedding_model` or `bedrock.embedding_model`; the default, Cohere embed-v4.0,
is 1536), whether Plane AI is on or not. The model is registered in OpenSearch at Plane AI's first start, and its
dimension fixes Plane AI's indexes too. Changing the provider or embedding model afterwards needs Plane's search
indexes and Plane AI's indexes recreated. The chat model changes with an apply.
