#include <stdint.h>
#include <stdio.h>

#define SENSOR_COUNT 100
#define WINDOW 5

uint16_t temp_buffer[SENSOR_COUNT];
uint16_t filtered_temp[SENSOR_COUNT];

uint16_t read_sensor()
{
    static uint16_t v = 300;
    v += (v % 7) - 3;
    return v;
}

uint16_t moving_avg(uint16_t *buff, int idx)
{
    if (idx < WINDOW) return buff[idx];
    uint32_t sum = 0;

    for (int i = idx - WINDOW; i < idx; i++)
        sum += buff[i];

    return sum / WINDOW;
}

int main()
{
    for (int i = 0; i < SENSOR_COUNT; i++)
    {
        temp_buffer[i] = read_sensor();
        filtered_temp[i] = moving_avg(temp_buffer, i);
    }

    for (int i = 0; i < SENSOR_COUNT; i++)
        printf("Raw: %u  Filtered: %u\n", temp_buffer[i], filtered_temp[i]);

    return 0;
}
