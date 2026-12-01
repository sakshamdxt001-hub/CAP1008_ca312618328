double* convertTemperature(double celsius, int* returnSize) {
    double* result = malloc(2 * sizeof(double));
    
    double kelvin = celsius + 273.15;
    double fahrenheit = (celsius * 9.0 / 5.0) + 32.0;
    
    result[0] = kelvin;
    result[1] = fahrenheit;
    
    *returnSize = 2;
    return result;
}
