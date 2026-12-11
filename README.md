# KNN Iris Classifier

## Usage

1. Run the script:

   ```bash
   python lec13_base.py
   ```

2. Enter the number of neighbors (`k`) when prompted.
3. View the model's accuracy and balanced accuracy in the console.
4. Input `sepal.length` and `petal.length` in the format `value1,value2` to predict the iris species.

## Example

**Console Interaction:**

```
Enter the number of neighbors (k) for KNN: 3
Model Accuracy: 0.90
Balanced Accuracy: 0.95
Enter the sepal.length and petal.length for the iris in the format 'sepal_length,petal_length': 5.1,1.8
Predicted label: Virginica
```

## Notes

- Ensure that the input for predictions is numeric and follows the correct format (`value1,value2`).
- Modify the dataset loading path in the script if necessary.

## License

This project is licensed under the [MIT License](https://opensource.org/licenses/MIT).

## Author

Developed by [Woojin Kim](https://github.com/woojin115)
