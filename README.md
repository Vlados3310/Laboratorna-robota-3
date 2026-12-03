#include <iostream>
#include <vector>
#include <string>
#include <iomanip>
#include <limits>
#include <algorithm>
#include <cctype>
#include <cstdlib>
#include <cmath>
#include <random>
#include <clocale>
#include <omp.h>

using namespace std;

const long long INF = numeric_limits<long long>::max() / 4;
const long long NEG_INF = -INF;
const long long MAX_WEIGHT = 1000000000000LL;

// Допомiжне введення 

int readInt(const string& message, int minValue, int maxValue)
{
    while (true)
    {
        cout << message;
        string text;

        if (!(cin >> text))
        {
            cout << "\nВведення завершено. Програму зупинено.\n";
            exit(0);
        }

        try
        {
            size_t position = 0;
            int value = stoi(text, &position);

            if (position == text.size() && value >= minValue && value <= maxValue)
                return value;
        }
        catch (...) {}

        cout << "Помилка! Введiть цiле число вiд "
            << minValue << " до " << maxValue << ".\n";
    }
}

long long readWeight()
{
    while (true)
    {
        string text;
        if (!(cin >> text))
        {
            cout << "\nВведення завершено. Програму зупинено.\n";
            exit(0);
        }

        string upper = text;
        transform(upper.begin(), upper.end(), upper.begin(),
            [](unsigned char c) { return static_cast<char>(toupper(c)); });

        if (upper == "INF" || upper == "INFINITY" || upper == "X" || text == "∞")
            return INF;

        try
        {
            size_t position = 0;
            long long value = stoll(text, &position);

            if (position == text.size() && value >= -MAX_WEIGHT && value <= MAX_WEIGHT)
                return value;
        }
        catch (...) {}

        cout << "Некоректне значення. Введiть цiле число або INF: ";
    }
}

int readThreadCount(const string& message)
{
    int maxThreads = max(1, omp_get_num_procs());
    return readInt(message, 1, maxThreads);
}

int readSecondThreadCount(int firstCount, const string& message)
{
    while (true)
    {
        int value = readThreadCount(message);
        if (value != firstCount)
            return value;

        cout << "Введiть iншу кiлькiсть потокiв, нiж у першому запуску.\n";
    }
}

// завадння 1
// варіант 3:
// C[i] = 0.75*B[i]^2 + 0.5*B[i] - 4.0
//        + (4.0*B[i]^2 - 1.0)*A[i] + 0.5

double calculateElement(double a, double b)
{
    return 0.75 * b * b + 0.5 * b - 4.0
        + (4.0 * b * b - 1.0) * a + 0.5;
}

void calculateSequential(const vector<double>& A,
    const vector<double>& B,
    vector<double>& C)
{
    for (int i = 0; i < static_cast<int>(A.size()); i++)
        C[i] = calculateElement(A[i], B[i]);
}

void calculateParallel(const vector<double>& A,
    const vector<double>& B,
    vector<double>& C,
    int threadCount)
{
    int n = static_cast<int>(A.size());

#pragma omp parallel for num_threads(threadCount) schedule(static)
    for (int i = 0; i < n; i++)
        C[i] = calculateElement(A[i], B[i]);
}

void task1()
{
    cout << "\n========== ЗАВДАННЯ 1. ОБЧИСЛЕННЯ МАСИВУ C ==========\n";
    cout << "Формула варiанта 3:\n";
    cout << "C[i] = 0.75*B[i]*B[i] + 0.5*B[i] - 4.0 + (4.0*B[i]*B[i] - 1.0)*A[i] + 0.5\n\n";

    int n = readInt("Введiть N (вiд 10000 до 1000000): ", 10000, 1000000);

    vector<double> A(n), B(n), Cseq(n), Cpar1(n), Cpar2(n);

    // масиви A і B автоматично заповнююця випадковими числами.
    random_device rd;
    mt19937_64 generator(rd());
    uniform_real_distribution<double> distribution(-10.0, 10.0);

    for (int i = 0; i < n; i++)
    {
        A[i] = distribution(generator);
        B[i] = distribution(generator);
    }

    cout << "Масиви A та B автоматично заповнено випадковими числами.\n";
    cout << "Масиви A, B та C не виводяться на екран.\n";

    int threads1 = readThreadCount("Введiть кiлькiсть потокiв для першого запуску: ");
    int threads2 = readSecondThreadCount(threads1,
        "Введiть кiлькiсть потокiв для другого запуску: ");

    double start = omp_get_wtime();
    calculateSequential(A, B, Cseq);
    double sequentialTime = omp_get_wtime() - start;

    start = omp_get_wtime();
    calculateParallel(A, B, Cpar1, threads1);
    double parallelTime1 = omp_get_wtime() - start;

    start = omp_get_wtime();
    calculateParallel(A, B, Cpar2, threads2);
    double parallelTime2 = omp_get_wtime() - start;

    bool same1 = true;
    bool same2 = true;
    for (int i = 0; i < n; i++)
    {
        if (fabs(Cseq[i] - Cpar1[i]) > 1e-9) same1 = false;
        if (fabs(Cseq[i] - Cpar2[i]) > 1e-9) same2 = false;
    }

    cout << fixed << setprecision(6);
    cout << "\n--------------- РЕЗУЛЬТАТИ ЗАВДАННЯ 1 ---------------\n";
    cout << "Розмiр масивiв: " << n << " елементiв\n";
    cout << "Послiдовний час: " << sequentialTime << " с\n";
    cout << "Паралельний час (" << threads1 << " потокiв): " << parallelTime1 << " с\n";
    cout << "Паралельний час (" << threads2 << " потокiв): " << parallelTime2 << " с\n";
    cout << "Перший паралельний результат: " << (same1 ? "збiгається" : "НЕ збiгається") << '\n';
    cout << "Другий паралельний результат: " << (same2 ? "збiгається" : "НЕ збiгається") << '\n';

    cout << "\nПершi 3 елементи для ручної перевiрки:\n";
    for (int i = 0; i < 3; i++)
    {
        cout << "i = " << i
            << " | A[i] = " << A[i]
            << " | B[i] = " << B[i]
            << " | C[i] = " << Cseq[i] << '\n';
    }
}

// завдання 2

struct FloydResult
{
    vector<vector<long long>> distance;
    vector<vector<int>> nextVertex;
};

long long addDistance(long long a, long long b)
{
    if (a == INF || b == INF) return INF;
    if (a == NEG_INF || b == NEG_INF) return NEG_INF;
    if (b > 0 && a > INF - b) return INF;
    if (b < 0 && a < NEG_INF - b) return NEG_INF;
    return a + b;
}

FloydResult createInitialResult(const vector<vector<long long>>& matrix)
{
    int n = static_cast<int>(matrix.size());
    FloydResult result;
    result.distance = matrix;
    result.nextVertex.assign(n, vector<int>(n, -1));

    for (int i = 0; i < n; i++)
        for (int j = 0; j < n; j++)
            if (matrix[i][j] != INF)
                result.nextVertex[i][j] = j;

    return result;
}

void markNegativeCyclePaths(FloydResult& result)
{
    int n = static_cast<int>(result.distance.size());
    vector<vector<long long>> oldDistance = result.distance;
    vector<int> negativeVertices;

    for (int k = 0; k < n; k++)
        if (oldDistance[k][k] < 0)
            negativeVertices.push_back(k);

    for (int k : negativeVertices)
    {
        for (int i = 0; i < n; i++)
        {
            if (oldDistance[i][k] == INF) continue;

            for (int j = 0; j < n; j++)
            {
                if (oldDistance[k][j] == INF) continue;
                result.distance[i][j] = NEG_INF;
                result.nextVertex[i][j] = -1;
            }
        }
    }
}

// послідвний варіант. Час вимiрюється в основному потоці.
FloydResult floydWarshallSequential(const vector<vector<long long>>& matrix)
{
    int n = static_cast<int>(matrix.size());
    FloydResult result = createInitialResult(matrix);

    vector<long long> rowK(n), columnK(n);
    vector<int> firstVertex(n);

    for (int k = 0; k < n; k++)
    {
        // збереження рядка i стовбця k, щоб не змінилися данні поточного кроку.
        for (int i = 0; i < n; i++)
        {
            columnK[i] = result.distance[i][k];
            firstVertex[i] = result.nextVertex[i][k];
            rowK[i] = result.distance[k][i];
        }

        for (int i = 0; i < n; i++)
        {
            if (columnK[i] == INF) continue;

            for (int j = 0; j < n; j++)
            {
                if (rowK[j] == INF) continue;

                long long newDistance = addDistance(columnK[i], rowK[j]);
                if (newDistance < result.distance[i][j])
                {
                    result.distance[i][j] = newDistance;
                    result.nextVertex[i][j] = firstVertex[i];
                }
            }
        }
    }

    markNegativeCyclePaths(result);
    return result;
}

struct ParallelResult
{
    FloydResult result;
    double totalTime = 0.0;
    int actualThreads = 0;
    vector<double> threadTimes;
};

ParallelResult floydWarshallParallel(const vector<vector<long long>>& matrix,
    int threadCount)
{
    double totalStart = omp_get_wtime();

    int n = static_cast<int>(matrix.size());
    ParallelResult info;
    info.result = createInitialResult(matrix);
    info.threadTimes.assign(threadCount, 0.0);

    vector<long long> rowK(n), columnK(n);
    vector<int> firstVertex(n);

#pragma omp parallel num_threads(threadCount) shared(info, rowK, columnK, firstVertex)
    {
        int threadId = omp_get_thread_num();
        double threadStart = omp_get_wtime();

#pragma omp single
        info.actualThreads = omp_get_num_threads();

        for (int k = 0; k < n; k++)
        {
            // один потік копіює k-i рядок i стовбець.
#pragma omp single
            {
                for (int i = 0; i < n; i++)
                {
                    columnK[i] = info.result.distance[i][k];
                    firstVertex[i] = info.result.nextVertex[i][k];
                    rowK[i] = info.result.distance[k][i];
                }
            }

            // потоки oпрацьовують різні рядки, тому запис не конфліктує.
#pragma omp for schedule(static)
            for (int i = 0; i < n; i++)
            {
                if (columnK[i] == INF) continue;

                for (int j = 0; j < n; j++)
                {
                    if (rowK[j] == INF) continue;

                    long long newDistance = addDistance(columnK[i], rowK[j]);
                    if (newDistance < info.result.distance[i][j])
                    {
                        info.result.distance[i][j] = newDistance;
                        info.result.nextVertex[i][j] = firstVertex[i];
                    }
                }
            }
        }

        // Час потоку включає обчислення та очiкування на бар'єрах.
        info.threadTimes[threadId] = omp_get_wtime() - threadStart;
    }

    markNegativeCyclePaths(info.result);
    info.totalTime = omp_get_wtime() - totalStart;
    return info;
}

bool hasNegativeCycle(const vector<vector<long long>>& distance)
{
    for (int i = 0; i < static_cast<int>(distance.size()); i++)
        if (distance[i][i] < 0)
            return true;
    return false;
}

// Генерацiя випадкової матрицi ваг без виводу на екран
vector<vector<long long>> generateRandomMatrix(int n)
{
    vector<vector<long long>> matrix(n, vector<long long>(n, INF));

    random_device rd;
    mt19937_64 generator(rd());
    uniform_int_distribution<int> edgeChance(1, 100);
    uniform_int_distribution<long long> weightDist(1, 50);

    for (int i = 0; i < n; i++)
    {
        for (int j = 0; j < n; j++)
        {
            if (i == j)
            {
                matrix[i][j] = 0;
            }
            else if (edgeChance(generator) <= 75) // ~75% ребер iснують
            {
                matrix[i][j] = weightDist(generator);
            }
        }
    }

    return matrix;
}

// Mматриця мінімальних відстаней
void printDistanceMatrix(const vector<vector<long long>>& distance)
{
    int n = static_cast<int>(distance.size());
    cout << "\nМатриця мiнiмальних вiдстаней:\n";
    cout << setw(8) << " ";

    for (int j = 0; j < n; j++)
        cout << setw(10) << j + 1;
    cout << '\n';

    for (int i = 0; i < n; i++)
    {
        cout << setw(8) << i + 1;
        for (int j = 0; j < n; j++)
        {
            if (distance[i][j] == INF) cout << setw(10) << "INF";
            else if (distance[i][j] == NEG_INF) cout << setw(10) << "-INF";
            else cout << setw(10) << distance[i][j];
        }
        cout << '\n';
    }
}

// матриця наступних вершин для відновлення маршруту
void printPathMatrix(const vector<vector<int>>& nextVertex)
{
    int n = static_cast<int>(nextVertex.size());
    cout << "\nМатриця наступних вершин (наступна вершина маршруту):\n";
    cout << setw(8) << " ";

    for (int j = 0; j < n; j++)
        cout << setw(8) << j + 1;
    cout << '\n';

    for (int i = 0; i < n; i++)
    {
        cout << setw(8) << i + 1;
        for (int j = 0; j < n; j++)
        {
            if (nextVertex[i][j] == -1) cout << setw(8) << "-";
            else cout << setw(8) << nextVertex[i][j] + 1;
        }
        cout << '\n';
    }
}

string getPath(int from, int to, const vector<vector<int>>& nextVertex)
{
    int n = static_cast<int>(nextVertex.size());

    if (nextVertex[from][to] == -1)
        return "Немає шляху";

    vector<int> path;
    int current = from;
    path.push_back(current);

    for (int step = 0; current != to && step < n; step++)
    {
        current = nextVertex[current][to];
        if (current == -1)
            return "Немає шляху";
        path.push_back(current);
    }

    if (current != to)
        return "Помилка вiдновлення маршруту";

    string result;
    for (int i = 0; i < static_cast<int>(path.size()); i++)
    {
        if (i > 0) result += " -> ";
        result += to_string(path[i] + 1);
    }
    return result;
}

void printParallelTimes(const ParallelResult& result, int requestedThreads)
{
    cout << "Загальний час паралельного виконання (" << requestedThreads
        << " потокiв): " << result.totalTime << " с\n";

    for (int i = 0; i < result.actualThreads; i++)
        cout << "Час потоку " << i << ": " << result.threadTimes[i] << " с\n";
}

void task2()
{
    cout << "\n========== ЗАВДАННЯ 2. АЛГОРИТМ ФЛОЙДА-УОРШЕЛЛА ==========\n";
    cout << "1 - Ввести матрицю вiдстаней вручну\n";
    cout << "2 - Згенерувати випадкову матрицю (тiльки замiр часу)\n";

    int inputMode = readInt("Оберiть спосiб задання графа: ", 1, 2);

    int n = 0;
    vector<vector<long long>> matrix;

    if (inputMode == 1)
    {
        n = readInt("Введiть кiлькiсть вершин графа (1..100): ", 1, 100);
        matrix.assign(n, vector<long long>(n, INF));

        cout << "\nВведiть матрицю вiдстаней " << n << "x" << n << " по рядках.\n";
        cout << "Можна вставити всi значення одним блоком (через пробiл або Enter).\n";
        cout << "Для вiдсутнього ребра введiть INF. Головна дiагональ має складатися з нулiв.\n\n";

        for (int i = 0; i < n; i++)
        {
            for (int j = 0; j < n; j++)
            {
                long long value = readWeight();

                if (i == j && value != 0)
                {
                    cout << "Помилка: елементи головної дiагоналi мають бути 0. Введiть значення ще раз: ";
                    j--;
                    continue;
                }

                matrix[i][j] = value;
            }
        }
    }
    else
    {
        n = readInt("Введiть кiлькiсть вершин графа (1..1500): ", 1, 1500);
        matrix = generateRandomMatrix(n);
        cout << "Матрицю " << n << "x" << n << " згенеровано автоматично (на екран не виводиться).\n";
    }

    int threads1 = readThreadCount("\nВведiть кiлькiсть потокiв для першого паралельного запуску: ");
    int threads2 = readSecondThreadCount(threads1,
        "Введiть iншу кiлькiсть потокiв для другого паралельного запуску: ");

    // послідвоний розрахунок
    double start = omp_get_wtime();
    FloydResult sequential = floydWarshallSequential(matrix);
    double sequentialTime = omp_get_wtime() - start;

    // два паралеьльні розрахунки з різною кулькістю потоків
    ParallelResult parallel1 = floydWarshallParallel(matrix, threads1);
    ParallelResult parallel2 = floydWarshallParallel(matrix, threads2);

    cout << fixed << setprecision(6);
    cout << "\n--------------- ЧАС ВИКОНАННЯ ЗАВДАННЯ 2 ---------------\n";
    cout << "Розмiр графа: " << n << "x" << n << " вершин\n";
    cout << "Послiдовний час (основний потiк): " << sequentialTime << " с\n\n";

    cout << "Перший паралельний запуск:\n";
    printParallelTimes(parallel1, threads1);

    cout << "\nДругий паралельний запуск:\n";
    printParallelTimes(parallel2, threads2);

    bool same1 = sequential.distance == parallel1.result.distance &&
        sequential.nextVertex == parallel1.result.nextVertex;
    bool same2 = sequential.distance == parallel2.result.distance &&
        sequential.nextVertex == parallel2.result.nextVertex;

    cout << "\nПеревiрка результатiв:\n";
    cout << "Перший паралельний результат: " << (same1 ? "збiгається" : "НЕ збiгається") << '\n';
    cout << "Другий паралельний результат: " << (same2 ? "збiгається" : "НЕ збiгається") << '\n';

    // Для згенерованої матрицi не виводимо великi таблицi та меню шляхiв
    if (inputMode == 2)
        return;

    if (hasNegativeCycle(sequential.distance))
    {
        cout << "\nУВАГА! Граф мiстить цикл вiд'ємної ваги.\n";
        cout << "Для пар, на якi впливає цей цикл, вiдстань позначено як -INF.\n";
    }

    // Mменю
    while (true)
    {
        cout << "\n========== МЕНЮ ==========\n";
        cout << "1 - Знайти шляхи для всiх пар вершин\n";
        cout << "2 - Знайти шлях мiж двома вершинами\n";
        cout << "0 - Вихiд\n";

        int choice = readInt("Ваш вибiр: ", 0, 2);

        if (choice == 0)
        {
            cout << "Завершення програми.\n";
            break;
        }
        else if (choice == 1)
        {
            printDistanceMatrix(sequential.distance);
            printPathMatrix(sequential.nextVertex);
        }
        else
        {
            int from = readInt("Початкова вершина: ", 1, n) - 1;
            int to = readInt("Кiнцева вершина: ", 1, n) - 1;

            if (sequential.distance[from][to] == INF)
            {
                cout << "Шляху мiж цими вершинами немає.\n";
            }
            else if (sequential.distance[from][to] == NEG_INF)
            {
                cout << "Мiнiмальна вiдстань не визначена через вiд'ємний цикл.\n";
            }
            else
            {
                cout << "Найкоротша вiдстань: " << sequential.distance[from][to] << '\n';
                cout << "Маршрут: " << getPath(from, to, sequential.nextVertex) << '\n';
            }
        }
    }
}

int main()
{
    setlocale(LC_ALL, "");
    omp_set_dynamic(0);

    cout << "1 - обчислення масиву C за формулою\n";
    cout << "2 - алгоритм Флойда-Уоршелла\n";

    int choice = readInt("Оберiть завдання: ", 1, 2);

    if (choice == 1)
        task1();
    else
        task2();

    cout << "\nПрограму завершено.\n";
    return 0;
}
