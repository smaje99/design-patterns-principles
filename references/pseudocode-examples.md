# Pseudocode Examples

## Contents

- Strategy versus simple conditional
- Layered versus vertical slice organization
- Value object for canonicalization and invariants
- Boundary DTO to validated domain flow
- Policy for contextual business rules
- Result or Either for expected outcomes
- Explicit dependency wiring versus hidden container logic
- Aggregate with repository and domain event
- Transactional outbox with idempotent consumer
- Simpler module over engineered abstraction

## Strategy Versus Simple Conditional

Use `Strategy` only when variation is growing or needs isolated testing.

```text
if shipping_method == "standard":
  return standard_cost(order)
if shipping_method == "express":
  return express_cost(order)
return international_cost(order)
```

Prefer a direct conditional when:

- there are few branches
- the branches are short
- new variants are rare

Escalate to `Strategy` when:

- new methods are added frequently
- pricing rules are large
- callers need pluggable selection

```text
interface ShippingPolicy:
  cost(order)

class StandardPolicy implements ShippingPolicy
class ExpressPolicy implements ShippingPolicy
class InternationalPolicy implements ShippingPolicy

policy = policy_registry.resolve(shipping_method)
return policy.cost(order)
```

## Layered Versus Vertical Slice Organization

Use `Vertical Slice` when a single capability keeps spreading changes across technical layers.

Layer-first organization:

```text
presentation/
  create_order_endpoint
application/
  create_order_service
domain/
  order
infrastructure/
  order_repository
  order_mapper
```

Slice-first organization:

```text
features/
  create_order/
    endpoint
    handler
    validation
    order_policy
    repository_port
    repository_adapter
```

Decision points:

- Prefer `Layered Architecture` when most flows are simple and shared technical conventions matter more than feature autonomy.
- Prefer `Vertical Slice` when one use case change regularly crosses multiple technical folders, causing scattered edits and weaker ownership.
- Combine `Vertical Slice` with `Hexagonal` when each feature also needs explicit ports and adapters around external dependencies.

## Value Object For Canonicalization And Invariants

Use a `Value Object` when a raw primitive should become a trusted domain value.

```text
value_object EmailAddress:
  function create(raw_email):
    canonical = trim(lowercase(raw_email))
    require canonical contains "@"
    require canonical domain is allowed_format
    return EmailAddress(canonical)
```

Benefits:

- canonicalization happens once
- invalid states are rejected before entering the domain
- repeated email checks disappear from services and repositories

Decision points:

- Use a DTO or boundary parser first if the payload itself is still malformed or structurally untrusted.
- Use a value object once the system is ready to express a domain-meaningful concept rather than a raw external field.

## Boundary DTO To Validated Domain Flow

Keep transport parsing, authorization, and domain invariants distinct.

```text
request_dto CreateCustomerInput:
  email
  display_name
  actor_claims

adapter handle_create_customer(request):
  dto = parse_and_validate_shape(request)
  use_case.create_customer(dto)

use_case create_customer(dto):
  require actor_can_create_customer(dto.actor_claims)
  email = EmailAddress.create(dto.email)
  name = DisplayName.create(dto.display_name)
  customer = Customer.register(email, name)
  customer_repository.save(customer)
  event_publisher.publish(CustomerCreated(customer.id))
```

Decision points:

- Keep schema and shape validation at the boundary.
- Keep authorization in the use case where actor and operation meet.
- Keep invariant-bearing validation in value objects and domain behavior.

## Policy For Contextual Business Rules

Use `Policy` when the decision depends on context rather than fixed invariants.

```text
policy DiscountPolicy:
  function discount_for(customer, cart, campaign_context):
    if customer.is_vip and campaign_context.is_active:
      return 0.20
    if cart.total >= threshold_for(customer.market):
      return 0.10
    return 0.00
```

Decision points:

- Prefer `Policy` when rules vary by actor, market, channel, or campaign context.
- Prefer `Specification` when the core need is a reusable yes/no predicate.
- Prefer `Rule Object` when individual rules need naming, ordering, or selective activation.

## Result Or Either For Expected Outcomes

Model expected failures explicitly when callers are supposed to handle them.

```text
function register_customer(input) -> Result<Customer, RegistrationError>:
  email = EmailAddress.create(input.email)
  if email is invalid:
    return Failure(InvalidEmail)
  if customer_repository.exists(email):
    return Failure(AlreadyRegistered)
  return Success(Customer.register(email))
```

Decision points:

- Prefer `Result` or `Either` for validation, business rejection, or absence that callers should branch on.
- Prefer exceptions for truly exceptional infrastructure failures or cases where local handling is not the normal contract.

## Explicit Dependency Wiring Versus Hidden Container Logic

Keep dependency wiring separate from business policy decisions.

```text
discount_policy = SeasonalDiscountPolicy(clock, campaign_repository)
register_customer = RegisterCustomer(customer_repository, discount_policy, event_publisher)
```

Over-hidden:

```text
register_customer = container.resolve("register_customer")
```

Decision points:

- Prefer explicit dependency injection when the dependency graph is still understandable.
- Use a dependency injector or container only when wiring complexity outweighs the loss of explicitness.

## Aggregate With Repository And Domain Event

Use when invariants matter more than CRUD convenience.

```text
aggregate Order:
  state status
  state lines

  function confirm(payment_status):
    require payment_status == "approved"
    require lines is not empty
    status = "confirmed"
    record domain_event OrderConfirmed(order_id)

application_service ConfirmOrder:
  order = order_repository.get(order_id)
  order.confirm(payment_status)
  order_repository.save(order)
  event_dispatcher.publish(order.recorded_events)
```

Decision points:

- If the main work is just field updates with weak invariants, prefer a simpler service flow.
- If publishing must be reliable across processes, pair the event with an outbox.

## Transactional Outbox With Idempotent Consumer

Use when state changes and event publication must stay consistent.

```text
transaction:
  invoice.mark_paid()
  invoice_repository.save(invoice)
  outbox.append(
    event_id = new_id(),
    type = "InvoicePaid",
    payload = { invoice_id, paid_at }
  )

background_publisher:
  for each unpublished_message in outbox:
    event_bus.publish(unpublished_message)
    outbox.mark_published(unpublished_message.event_id)

consumer handle InvoicePaid:
  if inbox.contains(event.event_id):
    return
  loyalty_service.apply_points(event.invoice_id)
  inbox.record(event.event_id)
```

Decision points:

- Add outbox only when you need cross-process delivery consistency.
- Add inbox or deduplication when duplicates are possible.

## Simpler Module Over Engineered Abstraction

Reject extra patterns when variation is weak.

Overbuilt:

```text
interface FormatterFactory
interface FormatterStrategy
class JsonFormatterStrategy
class CsvFormatterStrategy
class FormatterContext
class ExportFacade
```

Simpler:

```text
function export_report(report, format):
  if format == "json":
    return to_json(report)
  if format == "csv":
    return to_csv(report)
  raise UnsupportedFormat(format)
```

Prefer the simpler option when:

- there are few formats
- formatting rules are short
- extension pressure is low
- indirection would not reduce meaningful coupling
