~~~java
solution(int[] numbers) {
        TreeSet<Integer> treeSet = new TreeSet<>();
        for(int i = 0; i < numbers.length-1; i++) {
            for(int j = 0; j < numbers.length-1; j++) {
                treeSet.add(numbers[i]+numbers[j]);
            }
        }

        TreeSet<Integer> intsReverse =
                (TreeSet<Integer>)treeSet.descendingSet();

        return intsReverse.stream().mapToInt(Number::intValue).toArray();
    }
~~~