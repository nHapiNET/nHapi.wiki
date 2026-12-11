# Customising Validation

Every nHapi parser applies a validation context while it parses and encodes messages. You can swap the context to raise length limits, scope rules to one HL7 version or switch validation off. For validation in general, see [Validating a message](Validating-a-message).

Some options on this page arrive in the next release, after `3.2.4`. Each section says which version you need.

| Option                                                               |  Available   |
| -------------------------------------------------------------------- | :----------: |
| [Raise the FT limit with DefaultValidation](#with-defaultvalidation) | Next release |
| [Raise the FT limit with a custom context](#with-a-custom-context)   |   `3.2.x`    |
| [Scope a rule to one version](#scoping-to-a-version)                 |   `3.2.x`    |
| [Turn validation off with NoValidation](#with-novalidation)          | Next release |
| [Turn validation off with an empty context](#with-an-empty-context)  |   `3.2.x`    |

## Default rules

Parsers use `DefaultValidation` unless you set another context. It binds these rules to every HL7 version:

- Trims leading whitespace from FT (formatted text), ST (string) and TX (text data) values
- Limits FT values to 65,536 characters
- Limits ID (coded value for HL7-defined tables) and IS (coded value for user-defined tables) values to 200 characters

When a value breaks a size rule, parsing fails with a `DataTypeException`.

## Setting the context

`ValidationContext` is a property on `ParserBase`, so it works the same way on `PipeParser` and `DefaultXMLParser`. Set it when you create the parser:

```csharp
using NHapi.Base.Parser;
using NHapi.Base.Validation.Implementation;

var parser = new PipeParser { ValidationContext = new DefaultValidation() };
```

You can also assign it later:

```csharp
var parser = new PipeParser();
parser.ValidationContext = new ValidationContextImpl();
```

The context classes on this page all live in the `NHapi.Base.Validation.Implementation` namespace.

## Raising the FT limit

Some localisations allow much longer FT values than the default, for example large report text in OBX-5. [Issue #913](https://github.com/nHapiNET/nHapi/issues/913) asked for this for Australian messages, where AS 4700.2 allows up to 4 MB in v2.3.1 and up to 16 MB in v2.4.

### With DefaultValidation

> Available from the next release, after `3.2.4`.

Pass the maximum number of FT characters to the `DefaultValidation` constructor. Every other default rule stays the same.

```csharp
var parser = new PipeParser { ValidationContext = new DefaultValidation(16 * 1024 * 1024) };
```

The value must be at least 1, otherwise the constructor throws an `ArgumentOutOfRangeException`. The default limit is available as `DefaultValidation.DefaultMaxFtLength`.

### With a custom context

> Works on `3.2.x` and later.

Derive from `ValidationContextImpl` and add your own `RuleBinding` entries. A custom context replaces `DefaultValidation` completely, so copy across any default rules you want to keep. This example keeps them all and raises the FT limit to 16 × 1024 × 1024 characters:

```csharp
public class LargeFtValidation : ValidationContextImpl
{
    public LargeFtValidation()
    {
        var trim = new TrimLeadingWhitespace();
        PrimitiveRuleBindings.Add(new RuleBinding("*", "FT", trim));
        PrimitiveRuleBindings.Add(new RuleBinding("*", "ST", trim));
        PrimitiveRuleBindings.Add(new RuleBinding("*", "TX", trim));
        PrimitiveRuleBindings.Add(new RuleBinding("*", "FT", new SizeRule(16 * 1024 * 1024)));
        var size200 = new SizeRule(200);
        PrimitiveRuleBindings.Add(new RuleBinding("*", "ID", size200));
        PrimitiveRuleBindings.Add(new RuleBinding("*", "IS", size200));
    }
}
```

Then set it on the parser:

```csharp
var parser = new PipeParser { ValidationContext = new LargeFtValidation() };
```

## Scoping to a version

> Works on `3.2.x` and later.

The first argument to `RuleBinding` is the HL7 version the rule applies to. Use `"*"` for every version or an exact version string such as `"2.3.1"`. Any other value only applies when it matches the message's version exactly.

To raise the FT limit for v2.3.1 messages only, change the FT size binding in the custom context above:

```csharp
PrimitiveRuleBindings.Add(new RuleBinding("2.3.1", "FT", new SizeRule(16 * 1024 * 1024)));
```

With that change, messages of any other version get no FT size rule at all. Add a binding for each version you want to limit.

## Turning validation off

### With NoValidation

> Available from the next release, after `3.2.4`.

`NoValidation` has no rules, so the parser applies no primitive, message or encoding validation. It matches `NoValidation` in Java HAPI.

```csharp
var parser = new PipeParser { ValidationContext = new NoValidation() };
```

### With an empty context

> Works on `3.2.x` and later.

A new `ValidationContextImpl` starts with no rule bindings, so it has the same effect:

```csharp
var parser = new PipeParser();
parser.ValidationContext = new ValidationContextImpl();
```

Once you've upgraded, switch to `NoValidation` because it states the intent more clearly.

## See also

[NHapiTools](https://github.com/dib0/NHapiTools) is a community project with a set of ready-made validation rules and two context implementations, an automated context that discovers your own rule classes and a configurable context. Check its documentation for which nHapi versions it supports.
