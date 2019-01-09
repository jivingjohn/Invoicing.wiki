## Change Views to have the following
`				@foreach (var property in Model.GetType().GetProperties().Where(p => p.CanWrite))
				{
					if (!@property.GetCustomAttributesData().Any(p => p.AttributeType == typeof(Invoicing.Attributes.HiddenAttribute)))
					{`

## Add a Custom Attribute to Invoicing.Attributes
`	[AttributeUsage(AttributeTargets.All)]
	public class HiddenAttribute : Attribute
	{
		// This marks up an attribute so it is not displayed in a view
	}`

## Change BaseController to have a protected IBaseInterface<T> baseInterface and parameterless constructor
## Change each controller to set this baseInterface in it's constructor