# Editing payload shapes

The content shapes the `form_apply_edits` tool accepts when adding, updating, deleting, or reordering form content, and the invariants every edit must preserve. The read tools (`get_form` / `get_published_form` / `list_*`) return this same structure, so this reference also tells you how to interpret what you read.

> **What `form_apply_edits` can edit.** It edits fields and their layout: add / update / delete a field, reorder fields and groups, set a field's rich-text description (as HTML), set / clear a field's branch (skip/jump) logic via the `set_field_logic` / `clear_field_logic` ops — section (b), set the form's visual appearance (colors + next-button) via `set_form_appearance`, and set a group's page-break / label via `set_group` — section (d). A registered **`CUSTOM` (extension) field can also be added** — you bind it to an existing type/version via `customFieldTypeId` (see `walla://reference/custom-fields`), but you cannot author the custom field's input UI or value schema here.

> **Op envelope.** `form_apply_edits` takes `{ formId, ops: [...] }`, where each op is one of `add_field`, `update_field`, `delete_field`, `reorder`, `set_field_logic`, `clear_field_logic`, `set_form_appearance`, `set_group`. A field's content is passed **flattened** into an `add_field` / `update_field` op — its `fieldType`, `label`, `properties`, `validations`, and `descriptionHtml` are op keys, not a nested `field` object. Placement is part of the same `add_field` op (see "Placing the field"); only the `reorder` op carries a whole `formFieldsOrder`; logic is set with `set_field_logic` (see (b)); form-level appearance and a single group's page-break are set with `set_form_appearance` / `set_group` (see (d)).

> Cross-links: value catalogs are not repeated here. For the field-type list, per-type `properties` shapes, validation, and the option `id`/`value`/`label` model, see `walla://reference/field-types`. For the branch/condition/operator model, see `walla://reference/branch-logic`. The full document layout (`formFieldsOrder`, field objects, hidden fields) is in `walla://reference/form-model`.

---

## How content is shaped (orientation)

A form has two layers you work with:

| Layer | What it holds | Edited by |
|---|---|---|
| **Field objects** | One object per question/screen: a server-assigned `id`, `label`, `fieldType`, `properties`, `validations`, and its `logic` (branch/skip rules, read via `get_form`; the raw `branches` array it compiles to is storage-only), … | `add_field` / `update_field`; logic via `set_field_logic` / `clear_field_logic` |
| **`formFieldsOrder`** | The ordered grouping of field ids into pages/groups + submit + ending | `reorder` op (and `add_field` / `delete_field` update it for you) |

A field's body and its position in `formFieldsOrder` are separate concepts, but you do **not** splice them together by hand when adding or deleting: `add_field` places the new field for you (via an anchor), and `delete_field` removes its id from its group. (`delete_field` rejects the always-present `submit` system field; ending and reject fields can be deleted.) You write `formFieldsOrder` directly only for the `reorder` op.

---

## One tool for atomic draft edits

`form_apply_edits` is the only tool for draft edits. Each operation has a distinct input schema within `ops`.

Do not combine `reorder` with `add_field` or `set_group` in one batch. If the user requires either combination to be atomic, explain this limit. Do not split that request into separate write calls.

For a new contact question, use the format that the user specifies. If the format is unspecified, ask: phone number, email address, or both. Wait for the reply before you add contact fields.

For one edit, send one operation in `ops`. For related edits, send all operations in one call. For example:

```json
{
  "formId": "<form id from get_form>",
  "ops": [
    { "op": "update_field", "fieldId": "<field id from get_form>", "descriptionHtml": "<h3>Enter your name</h3>" }
  ]
}
```

| `op` | Effect |
|---|---|
| `add_field` | Add one field. Return its assigned field and option ids under `added`. |
| `update_field` | Merge supplied keys into one field. Arrays replace. |
| `delete_field` | Remove one non-system field and its layout entry. |
| `reorder` | Replace the complete field/group layout and preserve all fields. |
| `set_field_logic` | Replace one field's jump rules and default destination. |
| `clear_field_logic` | Remove rules and restore the system default destination. |
| `set_form_appearance` | Merge supplied colors and next-button settings. |
| `set_group` | Merge one existing group's page break and label. |

If validation or a draft mutation fails before commit, no operation in that batch changes the draft. This guarantee covers one batch only. It does not isolate the batch from edits by other clients.

If persistence confirmation fails or times out, edits can already be applied. This failure does not promise rollback. Read `get_form` before retrying the write.

Do not send parallel write calls for the same form. If another call is necessary, wait for the first result. Then read `get_form` again before the next edit. If a later call fails, separate calls can leave partial changes.

Declare bare `tempId` and `key` values without `@` on `add_field`; reference them as `@tempId` and `@key` only in later operations of that same batch. Put all `add_field` operations before `set_field_logic` operations so forward `goTo` jump targets resolve backwards. Across calls, aliases do not persist — use the assigned ids returned under `added` or read `get_form` again.

Draft edits do not publish. Publication and external actions are separate from this transaction. `publish_form` replaces the live form and can purge removed fields and soft-delete their uploaded files. When the user requests publication, call `publish_form`.

## (a) Adding a field

An `add_field` op carries the field's content as flat keys. The server assigns the field `id` — you do **not** supply one (read it back from `get_form` after the edit).

```jsonc
{
  "op": "add_field",
  "fieldType": "RADIO",           // required — one of the canonical field types
  "label": "What is your role?",  // required — question text, max 400 chars
  "properties": {                 // type-specific; shape is dictated by fieldType
    "options": [
      { "label": "Engineer" },   // no id/value on add — the server mints option ids; value defaults to label
      { "label": "Designer" }
    ]
  },
  "validations": {                // optional; omit for defaults (nothing required)
    "basic": { "isRequired": true }
  },
  "descriptionHtml": "<h3>Tip</h3><p>Pick the closest match.</p>",  // optional rich-text description, as HTML (lead with a heading)

  // placement — all optional; default = append at the very end (see "Placing the field"):
  "anchorFieldId": "fld_AbCdEf123",
  "position": "after",
  "intoGroup": false
}
```

### Key contract

| Key | Required | Rule |
|---|:---:|---|
| `fieldType` | yes | Must be a canonical type — see `walla://reference/field-types` for the full list and which types collect input. To add a `CUSTOM` (extension) field, bind a registered type via `customFieldTypeId` (+ optional `customFieldVersionId`) — see `walla://reference/custom-fields`. |
| `customFieldTypeId` | conditional | **`CUSTOM` only — required then.** The id of a registered custom field type from `list_custom_field_types`; never invent one. Ignored for built-in types. |
| `customFieldVersionId` | no | **`CUSTOM` only.** Pins a specific version of that type; omit to bind the type's latest. The host fills in the version's `outputSchema` (version-owned, never yours to set) and its default `properties`; send `properties` only to override those defaults for this placement — validated against the version's schema (see `walla://reference/custom-fields`). |
| `label` | yes | Max 400 characters. An **internal** plain-text name (response tables, exports, field lists) — **not shown to the respondent**; the respondent sees `descriptionHtml`. |
| `properties` | conditional | Required when the type has a configurable shape (choice options, grid rows/columns, scale bounds, payment config, …). Omit / `{}` for types that take none (e.g. plain date, address, description). The shape **must** match the type — see `walla://reference/field-types`. |
| `validations` | no | Omit to mean "no constraints." Only the validation kinds a type supports are honored (matrix in `walla://reference/field-types`). |
| `descriptionHtml` | no | The field's rich-text description, written as **HTML** (lead with a heading) — **this is the question the respondent sees** (`label` is just an internal name). Write the field's real question here as complete text; don't leave it empty, and don't reduce it to a bare `label` echo. See `walla://reference/field-descriptions` for the supported tags and attributes. |
| field `id` | — | **Server-assigned** — do **not** supply one. It appears in `get_form` output after the field is created. |
| `branches` | — | **Not an `add_field` / `update_field` key** — set a field's branch (skip/jump) logic with the dedicated `set_field_logic` / `clear_field_logic` ops instead (see (b)). |

### How `properties` / options are shaped

The `properties` object is **discriminated by `fieldType`** — there is one shape per type. Do not mix shapes. The catalog of shapes and defaults lives in `walla://reference/field-types`; the load-bearing rules for editing are:

- **Choice fields** (single/multi-select, dropdown, picture choice, scale, consent) carry `properties.options`, an array of `{ id, label, value }`.
- **Grid fields** carry `properties.rows` (`{ id, label }` — **no `value`**) and `properties.columns` (`{ id, label, value }`). Columns are the selectable axis; rows scope each sub-answer.
- Option/row/column ids are **assigned by the server** when you add a field — like the field id, you do **not** supply them on an add (any id you send is ignored and re-minted). To reference a new option in same-batch logic, give it a `key` instead (see below). On an `update_field` that edits an existing field's options, you DO pass back the real ids `get_form` gave you, so unchanged options keep their identity; option `value` still mirrors `label` by default.
- **Keep `value` equal to `label`** unless you deliberately need a distinct stored value. This is the system default and what downstream consumers expect.
- The visible text is `label`; matching/logic resolves to `value`; the authoring/output schema is keyed on `id`. (Full rationale in `walla://reference/field-types`.)

```jsonc
// grid field properties (CHECKBOX_GRID / RADIO_GRID / TABLE / RANKING)
// RANKING reuses this shape, but its rows are rank slots — see `walla://reference/field-types`
{
  "rows":    [ { "id": "r4Kp9", "label": "Speed" } ],
  "columns": [ { "id": "cN2vX", "label": "Good", "value": "Good" } ]
}
```

### Referencing a new field or its options before the server assigns ids

Because the server mints field and option ids on add, you cannot know them when you write a same-batch `set_field_logic`. Use aliases:

- On `add_field`, declare a bare `tempId` for the field and a bare `key` on each option (or grid row/column) **without** `@`: `{ "op": "add_field", "fieldType": "CHECKBOX", "tempId": "q1", "properties": { "options": [ { "key": "yes", "label": "Yes" }, { "key": "no", "label": "No" } ] } }`. Starting `tempId` or `key` with `@` fails with `invalid_args`.
- In LATER ops of the SAME batch, reference the field as `@q1` (in `set_field_logic`/`clear_field_logic` `fieldId`, a condition's `field`, a `goTo`'s `{ field }`/`{ ending }`, `add_field.anchorFieldId`, or `CUSTOM` `properties._observedFields`) and an option as `@yes` (in `choiceIds`). A `TABLE` row or column key, or a `RADIO_GRID` / `CHECKBOX_GRID` row key, also works as a `path` step. `update_field` and `delete_field` require assigned ids from `get_form` or `added` and reject `@tempId`. The tool resolves every `@alias` to the real id, then validates and writes.
- The result's `added` array echoes the mapping, one entry per added field: `{ index, fieldId, tempId?, options?: [{ key?, id, label? }], rows?, columns? }`. Use it (or a later `get_form`) to learn the assigned ids.

Aliases must be unique within the batch, never persist across calls, and resolve **backwards only** — an op may reference fields/options added by an EARLIER op in the same `ops` array, never a later one (a forward reference is `invalid_args`). A real id never starts with `@`, so you can freely mix resolved ids and aliases. This collapses the old add → re-read → `set_field_logic` round-trip into a single call. `LINEAR` derives its options from `min`/`max`, so it takes no option keys.

**Batch ordering for forward jumps (`goTo`).** Skip logic usually jumps from an earlier question to a later one, while `@aliases` resolve **backwards only** in `ops` order. When building multiple questions with logic in one batch, place **all `add_field` ops first** (in display order) and **all `set_field_logic` ops after them**:

```jsonc
{
  "formId": "<formId>",
  "ops": [
    {
      "op": "add_field",
      "fieldType": "RADIO_GRID",
      "tempId": "satisfaction_grid",
      "label": "Service ratings",
      "descriptionHtml": "<h3>Rate each area</h3>",
      "properties": {
        "rows": [{ "key": "row_speed", "label": "Speed" }],
        "columns": [{ "label": "Good" }, { "label": "Poor" }]
      }
    },
    { "op": "add_field", "fieldType": "SHORT_TEXT", "label": "Follow-up", "descriptionHtml": "<h3>What went wrong?</h3>" },
    { "op": "add_field", "fieldType": "RADIO", "tempId": "survey_frequency", "label": "Usage frequency", "descriptionHtml": "<h3>How often do you visit?</h3>", "properties": { "options": [{ "label": "Weekly" }, { "label": "Monthly" }] } },
    {
      "op": "set_field_logic",
      "fieldId": "@satisfaction_grid",
      "rules": [
        {
          "when": [{ "field": "@satisfaction_grid", "path": ["@row_speed"], "operator": "CONTAINS_ANY", "value": ["Good"] }],
          "goTo": { "field": "@survey_frequency" }
        }
      ]
    }
  ]
}
```

### Placing the field

`add_field` positions the new field itself — you do **not** write `formFieldsOrder` for an add. The placement keys (all optional):

- **No anchor** → the field is appended **after the last group**, at the end of the question flow, **just before the submit step**.
- **`anchorFieldId`** names an existing placed field (from `get_form`) or `@<tempId>` of a question field added earlier in the same batch. **`position`** is `"before"` or `"after"` it (default `"after"`).
- **`intoGroup`**: `true` puts the new field **inside the anchor's group**, next to it; `false` (or omitted) starts a **new group** just above/below the anchor's group.

The submit step is a **system field that always stays last** — you cannot place a field on it or anchor to it. For the **first** field in a new/empty form, just omit the anchor and it lands before submit.

**Adding several fields in order.** To add multiple fields in a chosen order, issue bare `add_field` ops (no anchor) in that order — they append in call order. Within a single batch, same-anchor adds also preserve order. But if you anchor across **separate** `form_apply_edits` calls, anchor each new field off the **previously-added** field's id (re-read it from `get_form` between calls) — reusing one fixed anchor across calls reverses the result.

**Grouping questions into sections.** Each bare `add_field` (no anchor) lands in its **own new group**, so a survey built entirely from bare adds ends up flat — one question per group. For a multi-question survey, consider grouping related questions into labeled sections instead: give the section's first field a `tempId` (or use an existing field's id), then anchor subsequent fields to it with `anchorFieldId: "@<tempId>"` and `intoGroup: true` (they join that same group in one batch); a new section starts whenever you add without `intoGroup`. `intoGroup` only takes effect **with** an anchor — on a bare add it is ignored. To name a section, re-read `get_form` for the minted `group_*` id, then `set_group { groupId, label }` (see (d)). This is optional structure — a short one-page form needs no sections.

A bad anchor — an unknown id, or a submit/ending field (you cannot place a question there) — returns `invalid_args`. To move an **existing** field, use the `reorder` op (c), not `add_field`.

Adding an **ending** field (e.g. `ENDING_REDIRECT`, `ENDING_DESCRIPTION`) is the exception: it routes into the `ending` group and **ignores** the placement keys above — ending screens have their own ordering.

---

## (b) Branch (skip/jump) logic — editable via `set_field_logic` / `clear_field_logic`

`form_apply_edits` sets a field's logic with the `set_field_logic` op (and clears it with `clear_field_logic`). You author logic in a **friendly** shape — `{ fieldId, rules?: [...], otherwise?: <goTo> }` — and `get_form` returns each field's logic in that same shape, so read → modify → write. Each rule is `{ when: [<condition>...], goTo: <target> }`: pass the option **ids** (read from `get_form`) as `choiceIds` to match a choice answer, or a literal `value` for text/number/date answers; a per-condition `connector` (`'and'`/`'or'`) folds left-to-right with **no precedence** (`[A, or B, and C]` = `((A or B) and C)`), and the first condition's connector just seeds the accumulator. `set_field_logic` REPLACES the field's logic, always appends one mandatory tool-owned `ALWAYS` default branch last (its target is the op's `otherwise`; default = continue to the next field, or — on the submit field — the default ending), and refuses to overwrite a field whose stored branches are not friendly-representable (edit those in the Walla editor). The raw branch shape below is what your friendly logic compiles to; the condition/operator model is in `walla://reference/branch-logic`. For sub-answer and hidden-field conditions, see "Sub-answer and hidden-field conditions" below.

A branch is one routing rule on a field: *"when `conditions` hold, JUMP to `target`."* A field's `branches` array holds objects of this shape:

```jsonc
{
  "id": "br_7yHk2",            // unique within the field's branches; not a default-branch id
  "parentId": "fld_AbCdEf123", // the id of the field this branch belongs to
  "conditions": [
    {
      // first condition: conditionPrefix is not load-bearing (no preceding condition
      // to combine with). AND/OR only matters from the SECOND condition onward.
      "operands": [                       // exactly 2 operands when present
        { "type": "FIELD",  "value": { "id": "fld_AbCdEf123" } },
        { "type": "CHOICE", "value": { "choiceIds": ["Wq8RtY2bP"] } }
      ],
      "operator": "CONTAINS_ANY"          // see branch-logic for the operator catalog
    },
    {
      "conditionPrefix": "AND",           // combines THIS condition with the one above
      "operands": [
        { "type": "FIELD",  "value": { "id": "fld_Other" } },
        { "type": "CHOICE", "value": { "choiceIds": ["optYes"] } }
      ],
      "operator": "CONTAINS_ANY"
    }
  ],
  "action": {
    "id": "br_7yHk2-action",
    "type": "JUMP",                       // only JUMP exists
    "target": { "type": "FIELD", "value": "fld_NextOne" }
  }
}
```

### How to read a branch

- `action.type` is always `"JUMP"`. `action.target.type` is one of `"FIELD"`, `"SUBMIT"`, `"ENDING"`.
- `action.target.value` is either a **sentinel** or a node id:
  - `{ "type": "FIELD", "value": "NEXT" }` — go to the next field in order.
  - `{ "type": "FIELD", "value": "<fieldId>" }` — jump to a specific field.
  - `{ "type": "FIELD", "value": "SUBMIT" }` — the FIELD→submit-node form; terminates at the submit node.
  - `{ "type": "ENDING", "value": "SUBMIT" }` — the default submit/ending screen. This is how authored submit-node branches are written (see "Submit-node branches" below).
  - `{ "type": "ENDING", "value": "<endingId>" }` — a specific ending screen.
  - A bare `{ "type": "SUBMIT" }` is a runtime-accepted terminal form (the walker keys on `type === "SUBMIT"`); authored submit destinations are written as `type: "ENDING"`.
- A **conditional** condition has **exactly 2 `operands`** plus an `operator`. Compound logic is an *array* of conditions chained by each one's `conditionPrefix` (`AND`/`OR`) — never by adding more than two operands. The `conditionPrefix` selects how a condition combines with the **preceding** one, so it is only meaningful from the second condition onward.
- A **default** condition is `{ "conditionPrefix": "ALWAYS" }` with **no** `operands` and **no** `operator`.
- For a `CHOICE` operand, `value.choiceIds` references **current option ids** of the compared field. A choiceId not in the field's options means the branch draws no edge at runtime.
- Operand/operator value catalogs and how each operand resolves at fill time live in `walla://reference/branch-logic`.

### Submit-node branches target endings

The submit node carries branches whose targets are **endings** (`type: "ENDING"`), not fields. Its default branch targets `{ "type": "ENDING", "value": "SUBMIT" }` (the default submit screen). Conditional submit branches select a specific ending by `{ "type": "ENDING", "value": "<endingId>" }`.

### Sub-answer and hidden-field conditions

A friendly condition has these keys:

| Key | Rule |
|---|---|
| `field` | A field id, an earlier `@tempId`, or `"hidden-<id>"` for a hidden field. |
| `path` | Optional. One string per step into the answer. It requires `value`. |
| `value` | Without `path`: a string or number. The tool stores it as a string. |
| `value` with `path` | The leaf type: string, number, boolean, or an array of these. |
| `choiceIds` | Whole-answer choice fields only. Never combine it with `path`. |
| `operator` | See `walla://reference/branch-logic` §5. |
| `connector` | `"and"` or `"or"`. The first condition ignores it. |

A condition with `path` compiles to `FIELD_PATH` and a typed `CONSTANT`. A condition without `path` compiles to `FIELD` and either `CHOICE` or a string `CONSTANT`.
`get_form` returns `path` and the typed `value` as you wrote them.

| Source | `path` | `value` example |
|---|---|---|
| `RADIO_GRID` / `CHECKBOX_GRID` row | `["<rowId>"]` | `["Good"]` |
| `RANKING` slot | `["rank-1"]` | `["Speed"]` |
| `TABLE` cell | `["<rowId>", "<columnId>"]` | `"3"` |
| `CUSTOM` nested property | `["customer", "orders", "0", "total"]` | `0` |
| Hidden field | none | `"newsletter"` |

Path rules:

- Steps follow the field's stored output schema. See `walla://reference/branch-logic` §3.
- A grid row or ranking slot holds an array of column **values**, not column ids, so its `value` is an array such as `["Good"]`.
- A table cell holds a string, so its `value` is a string such as `"3"`.
- Array indices are zero-based decimal strings, such as `"0"`.
- Each step is one literal key. A key with dots, such as `"a.b"`, stays one step.
- `@<key>` steps resolve for `TABLE` rows and columns and for `RADIO_GRID` / `CHECKBOX_GRID` rows added earlier in the batch.
- Choice-grid and ranking columns are never path steps. Put the column value in `value`.
- A `RANKING` step uses a generated slot id, such as `rank-1`.
- A path has at least one step. A custom answer that is an array at the root starts with an index, such as `["0"]`.
- Custom steps are literal. A custom key that starts with `@` is not an alias.
- A path must end at a comparable leaf. A table row or a custom object is rejected.
- A number leaf takes a JSON number, such as `5`, not the string `"5"`.
- `0` and `false` work as `value` and count as answers.

Fields without paths:

- `RADIO`, `CHECKBOX`, `DROPDOWN`, `DROPDOWN_MULTI`, `PICTURE_CHOICE`, `LINEAR`, and `PRIVACY_POLICY_INFORMATION` take no `path`. Compare them with `choiceIds` that hold option ids.
- A hidden field takes no `path`. Give it a string `value`.
- `"hidden-<id>"` must name a hidden field of the form. See `walla://reference/form-model`.
- Build it from the hidden field `id`, because the `label` is the URL parameter name. For `{ "id": "k3Xw9Qa", "label": "utm_source" }`, write `"hidden-k3Xw9Qa"`, not `"hidden-utm_source"`.
- Never use `"hidden-<id>"` in a `goTo`.
- `create_automation` and `update_automation` conditions do not accept `path`.

Example: a grid row and a hidden field, joined by `and`:

```json
{
  "op": "set_field_logic",
  "fieldId": "fld_grid",
  "rules": [
    {
      "when": [
        { "field": "fld_grid", "path": ["r4Kp9"], "operator": "CONTAINS_ANY", "value": ["Good"] },
        { "connector": "and", "field": "hidden-k3Xw9Qa", "operator": "EQUAL", "value": "newsletter" }
      ],
      "goTo": { "field": "fld_followup" }
    }
  ]
}
```

More `when` entries:

```jsonc
// Ranking: "Speed" holds rank 1.
{ "field": "fld_rank", "path": ["rank-1"], "operator": "CONTAINS_ANY", "value": ["Speed"] }
// Table cell from a TABLE added earlier in this batch (tempId "t1", row key "row_a", column key "col_qty").
{ "field": "@t1", "path": ["@row_a", "@col_qty"], "operator": "EQUAL", "value": "3" }
// Custom boolean leaf. false is a real answer.
{ "field": "fld_custom", "path": ["customer", "active"], "operator": "EQUAL", "value": false }
// Custom key that contains a dot: one step.
{ "field": "fld_custom", "path": ["plan.v2", "seats"], "operator": "GREATER_THAN", "value": 0 }
```

These requests return `invalid_args`:

| Request | Reason |
|---|---|
| `path` with `choiceIds` | A path compares a typed `value` only. |
| `path` without `value` | A path needs a constant. |
| `path` on an option field or a hidden field | These answers have no sub-answer paths. |
| A path that does not exist, or ends at an object | The leaf is missing or not comparable. |
| A `value` of the wrong type | The constant must match the leaf type. |
| An unknown `"hidden-<id>"` | The form has no such hidden field. |
| `update_field` that removes a row or column used by a path | The change would break the condition. |
| `delete_field` on a field that a condition reads | The change would leave a dangling reference. |

Clear or change the logic first, in an earlier op of the same batch.
`publish_form` also rejects invalid paths, incomplete conditions, and missing hidden fields.
`form_apply_edits` cannot edit a custom field's output schema or hidden-field definitions.

---

## (c) Reordering fields and groups within `formFieldsOrder`

The `reorder` op replaces the form's `formFieldsOrder` object. `formFieldsOrder` controls page/screen layout and field sequence. Its shape:

```jsonc
{
  "submit": { "children": ["fld_submit"] },        // always present
  "ending": { "children": ["end_thanks"] },        // optional
  "group_a1b2c": {                                  // one per page/group; key must match group_<slug>
    "order": 0,                                     // render order among groups (the server renumbers this)
    "chaining": "APPEND",                           // APPEND | PRESS_BUTTON
    "children": ["fld_AbCdEf123", "fld_NextOne"],   // ordered field ids in this group
    "label": "Section 1"                            // optional editor label
  }
}
```

The `reorder` op takes the **full** updated object. The shapes you produce:

- **Move a field within / across groups** — remove its id from the source group's `children` and splice it into the target group's `children` at the desired index.
- **Reorder fields in a group** — reorder the strings in that group's `children`.
- **Reorder groups (pages)** — change each group's `order`. The server **renumbers `order`** into a clean sequence, so small gaps or duplicates are tolerated — just keep the relative order you intend.
- **New group** — add a `group_<slug>` key whose `slug` matches `^[A-Za-z0-9_-]+$` (only `submit`, `ending`, and `group_*` keys are permitted). Set its `order`, `chaining` (default `"APPEND"`), and `children`.

> Adding or deleting a field is done by the `add_field` / `delete_field` ops in (a) — those update `formFieldsOrder` for you. Write `formFieldsOrder` yourself only for `reorder`.

---

## (d) Form-level settings — `set_form_appearance` and `set_group`

Two ops edit form-level settings that live outside any single field: the form's visual appearance (colors + next-button) and a group's page-break boundary / label. Both are **partial-merge singletons** — you send only the keys you want to change, and every other existing key is preserved. (These settings live on the form's `data` map; see `walla://reference/form-model` for where they sit and how page-breaks render.)

### `set_form_appearance` — colors + next-button

A form-level **partial update (merge)** of `colorPalette` and `pageTransitionSetting`:

```jsonc
{
  "op": "set_form_appearance",
  "colorPalette": {
    "primary": "#007eff",            // hex — button color
    "background": "#ffffff",         // hex — page background
    "foreground": "#111111",         // hex, or null → "auto" (clears the key)
    "primaryForeground": null        // hex (button text color), or null → "auto"
  },
  "pageTransitionSetting": {
    "hideNextButton": false,
    "nextButtonLabel": "Continue"    // ≤ 20 chars
  }
}
```

Merge semantics:
- Only the keys you send overwrite existing values.
- `colorPalette.primary` / `background` are always-present required values → **preserved by partial merge, never dropped**.
- `foreground` / `primaryForeground`: a hex string sets it; `null` resets it to "auto" (the key is removed); omitting it leaves it unchanged.
- `pageTransitionSetting` is also partial-merged into the existing object.

Validation (`invalid_args`):
- Each color must be a 6-digit hex string (`#rrggbb`, case-insensitive).
- `nextButtonLabel` length ≤ 20.
- An empty op (neither `colorPalette` nor `pageTransitionSetting`, or no valid key inside either) is rejected.

### `set_group` — page-break (`chaining`) + label

A group-level **partial update (merge)** that sets a page boundary (`chaining`) and/or the group's editor label. Both are properties of the same `group_*` entry, so one op covers both:

```jsonc
{
  "op": "set_group",
  "groupId": "group_a1b2c",          // from get_form's groups[].groupId
  "chaining": "PRESS_BUTTON",        // page boundary — "PRESS_BUTTON" = page ends at this group
  "label": "Section 1"               // group label, or null → removes the label
}
```

Merge semantics (same as `set_form_appearance`):
- Only the keys you send overwrite the existing group. Sending `chaining` alone toggles the page boundary; sending `label` alone changes only the label; sending both changes both.
- `label`: a string sets it; `null` removes it (no label); omitting it leaves it unchanged.

Validation (`invalid_args` / `not_found`):
- `groupId` must be a real `group_*` in the current order. Unknown → `not_found`; `submit` / `ending` (which are not question groups and have no `chaining` / `label`) → `invalid_args`.
- `chaining` must be `"APPEND"` or `"PRESS_BUTTON"`.
- `label` must be a string ≤ 30 chars, or `null`.
- An empty op (neither `chaining` nor `label`) is rejected.

`set_group` targets **groups that already exist** at the start of the batch — the server mints group ids (there is no group alias), so to page-break a group you must first read its `groupId` from `get_form`'s `groups` view, then `set_group { groupId, chaining }`.

Batch guard:
- `set_group` and `reorder` **cannot be combined in one batch** because both rewrite `formFieldsOrder`. If atomicity is not required, use separate sequential calls.
- `add_field` and `reorder` **cannot be combined in one batch**. If atomicity is not required, add fields first. Then read `get_form` before a separate reorder call.
- If the user requires either combination to be atomic, explain this limit. Do not split that request into separate write calls.
- `set_group` may coexist with `add_field` as long as it targets a group that already existed before the batch (new groups added in the same batch are not yet addressable).
- `set_form_appearance` composes freely with anything (it is independent of field structure).

---

## Invariants every edit must preserve

The tool validates these and rejects an edit that would break them (`invalid_args`).

| Invariant | Rule |
|---|---|
| **Option `{id,label,value}` consistency** | Every option carries all three strings. `id` is unique within the field; `value` defaults to `label`. Grid rows carry only `{id,label}`. |
| **Option ids are never reused** | Option/row/column ids are opaque and permanent. Never re-issue an id that existed before, even after deletion. Generate new ids for new content. (The field `id` itself is server-assigned, so you never mint one.) On add the server assigns option/row/column ids too (like the field id), so you cannot pre-key anything by them in the same op; on update your ids are the stable anchor and are preserved. |
| **`id` is the stable anchor** | Renaming a `label` (or changing a `value`) must keep the option `id` unchanged — branch `choiceIds` and quota keys reference ids, so rotating ids silently breaks existing logic. |
| **`properties` matches `fieldType`** | The `properties` shape must be the one that type expects. A mismatched shape is invalid even if it round-trips. |
| **`formFieldsOrder` integrity** | `submit.children` always exists; group keys are only `submit` / `ending` / `group_*`; every id in any `children` must correspond to a real field, and every field must appear in exactly one group. (The server renumbers `order`, so contiguity is not something you must hand-maintain.) |

Branches obey invariants `set_field_logic` enforces for you — the `ALWAYS` default branch is always last and is mandatory (the tool appends it from your `otherwise`, so a no-match answer always falls through to it rather than dead-ending), and every condition references a real field, real option ids, and (on the submit field) a real ending — a dangling reference is rejected with `invalid_args`. You don't hand-author the trailing default; you supply rules + an `otherwise`, and the tool builds the branch array.

> Error semantics for rejected edits (forbidden / not_found / invalid_args / payment_required / internal) follow the standard error contract described in the server instructions; not repeated here.

## Paid features

> **`update_field` deep-merges, it does not replace.** `properties` and `validations` you send are merged
> **into** the field's existing objects, recursing into nested objects and overwriting only the leaves you
> include (arrays and primitives are overwritten whole). Two consequences: (a) you may send just the keys you
> are changing — untouched settings survive; (b) **you cannot remove a setting by omitting it.** To clear one,
> send its off-value explicitly (`validations.quota.config: null`,
> `properties.isFileVolumeLimited: false`). Sending a trimmed-down `validations` object does **not** delete the
> kinds you left out.

Some field types and settings require a paid team plan. Setting one on a team whose plan lacks it rejects the **whole batch** with `payment_required` — a retryable error that carries a short upgrade message (the feature, the required plan, and an upgrade link). Relay that message to the user, then retry without the paid setting if the rest should still apply. Plan-gated surfaces:

| Surface | Where in an op | Gated values |
|---|---|---|
| Paid field **types** | `add_field` `fieldType` | `TOSS_PAYMENTS`, `SECRETS`, `ENDING_DESCRIPTION`, `ENDING_REDIRECT`. `CUSTOM` is **not** gated here — attaching an already-registered custom field type is open to every plan; the plan caps only how many types a team may create (see `walla://reference/custom-fields`). |
| Response **quota** | `validations.quota.config` on `update_field` (non-empty) | per-option response caps; set after the field exists — quota on add_field is rejected (option ids are assigned on create) |
| File **volume limit** | `properties.isFileVolumeLimited: true` | upload size cap |
| Numeric/custom **option values** | option / grid-column `value` ≠ `label` (on `update_field`) | scored choices |
| Reject **redirect** | `properties.redirectEnabled: true` on a `REJECT` field (the switch alone, whatever the address) | Pro. The `REJECT` field type itself is free, and sending `redirectEnabled: false` turns the redirect off on any plan. |
| **Phone verification** | `validations.phoneVerification.enabled` on `add_field` / `update_field` | `true` only (Enterprise). Sending `false` is free, so a downgraded team can still turn it off — but you must send it **explicitly**: omitting the key leaves the option ON (see the merge note above). |
