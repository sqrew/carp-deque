# Deque Examples

## Basic FIFO Queue

```clojure
(use Deque)

(defn main []
  (let [q (Deque.new)]
    (do
      (push-back! &q 1)
      (push-back! &q 2)
      (push-back! &q 3)
      
      (while (not (empty? &q))
        (IO.println &(str (pop-front! &q)))) ; 1, 2, 3
    )))
```

## Sliding Window Pattern

Deques are excellent for maintaining a fixed-size window of recent values.

```clojure
(use Deque)

(defn process-stream [val]
  (let [window (Deque.new)
        max-size 5]
    (do
      (push-back! &window val)
      (while (> (length &window) max-size)
        (ignore (pop-front! &window)))
      (IO.println &(str* "Average: " (str (/ (reduce &(fn [acc x] (+ acc @x)) 0 &window) 
                                             (length &window))))))))
```

## Deque as a Stack (LIFO)

```clojure
(use Deque)

(let [dq (Deque.new)]
  (do
    (push-front! &dq 1)
    (push-front! &dq 2)
    (IO.println &(str (pop-front! &dq))) ; Just 2
  ))
```

## Random Access & Iteration

```clojure
(let [dq (Deque.from-array [1 2 3 4 5])]
  (do
    (IO.println &(str (nth &dq 2))) ; Just 3
    (doall &(fn [x] (IO.print &(str* (str @x) " "))) &dq) ; 1 2 3 4 5 
  ))
```
