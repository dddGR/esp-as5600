# ESP-AS5600

Simple ESP-IDF library to connect ESP32 to AS5600 sensor.

- [Overview](#overview)
- [Example](#example)
- [Documentation](#documentation)

## Overview

ESP-AS5600 allows ESP32 to communicate with AS5600 sensor. As there are multiple of I2C controllers on the board, you can use any of them.

## Example

- Include header

```c
#include "esp_as5600.h"
```

- Creating an AS5600 handle:

```c
#define I2C_PORT        (I2C_NUM_0)
#define PIN_SENSOR_SDA  (GPIO_NUM_21)
#define PIN_SENSOR_SCL  (GPIO_NUM_22)

static i2c_master_bus_handle_t i2c_bus_hdl;
static i2c_master_dev_handle_t as5600_hdl;

void app_main()
{
    {
        i2c_master_bus_config_t bus_config = {
            .i2c_port                     = I2C_PORT,
            .sda_io_num                   = PIN_SENSOR_SDA,
            .scl_io_num                   = PIN_SENSOR_SCL,
            .clk_source                   = I2C_CLK_SRC_DEFAULT,
            .glitch_ignore_cnt            = 7,
            .flags.enable_internal_pullup = true,
        };

        i2c_device_config_t dev_config = {
            .dev_addr_length = I2C_ADDR_BIT_LEN_7,
            .device_address  = AS5600_DEFAULT_ADDRESS,
            .scl_speed_hz    = 100000UL,
        };
        as5600_init(&i2c_bus_hdl, &bus_config, &as5600_hdl, &dev_config);
    }
}
```

- Reading raw angle:

```c
uint16_t raw_angle = 0;
as5600_get_raw_angle(as5600_hdl, &raw_angle);

ESP_LOGI(TAG, "as5600 reading: raw -> %f", AS5600_TO_ANGULAR(raw_angle));
```

- Burning settings:

```c
// burning
as5600_burn_settings_context_t context = {};
as5600_set_mang(as5600_hdl, AS5600_FROM_ANGULAR(180), &context);

pdMS_TO_TICKS(100);

as5600_burn_settings(as5600_hdl, &context);

// verification
pdMS_TO_TICKS(100);
bool success = as5600_burn_verify(as5600_hdl, AS5600_BURN_SETTINGS, &context);
```

## Documentation

There is no separate document with explanation of interfaces.  
Header file is richly detailed, please refer to that.
