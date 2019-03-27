**Simple capacitor example:**
```
{
	"id": "basic",
	"display_name": "Basic",
	"description": "Hello world!",
	"capacity": 10000,
	"max_input_rate": 100,
	"max_output_rate": 100,
	"base_color": "FFFFFF",
	"trim_color": "00FFFF"
}
```

**Capacitor with constant storage loss type (loses 50 FE/t) and input loss type (loses 500 FE on input):**
```
{
	"id": "lossy",
	"display_name": "Lossy",
	"description": "Not very good at managing power",
	"capacity": 50000,
	"max_input_rate": 1000,
	"max_output_rate": 1000,
	"base_color": "ffcc00",
	"trim_color": "e03131",
	"storage_loss_type": "constant",
	"storage_loss_data": {
		"loss_value": 50,
		"loss_delay": 1
	},
        "input_loss_type": "constant",
        "input_loss_value": 500
}
```